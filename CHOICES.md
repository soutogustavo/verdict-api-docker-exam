# Design Choices: Verdict API
 
This document explains the main decisions behind the Verdict API container image, its Compose stack and its CI pipeline.
 
---
 
## 1. Base image selection
 
**Choice:** `python:3.12-slim` (Debian 13), used in **both** the build and the final stage.
 
**Why `slim`:**
- It is much smaller than the full `python:3.12` image. The full image ships compilers, headers and many system tools that are not needed at runtime. Fewer packages also mean fewer potential vulnerabilities for Trivy to report and for us to patch.
- It is still a complete Debian system based on **glibc**, with `apt` available. That is enough to install the few system packages the runtime needs (`curl` for the healthcheck) and to apply security updates.
 
**Alternatives considered:**
 
| Option | Why it was not chosen |
|---|---|
| `python:3.12` (full) | Several hundred MB larger and a bigger attack surface, with no runtime benefit |
| `python:3.12-alpine` | Alpine uses **musl** instead of glibc. Most wheels on PyPI (`numpy`, `onnxruntime`, `grpcio`, `tokenizers`, used by `fastembed`) are built for glibc (`manylinux`). On Alpine they would have to be compiled from source or might not work at all, which means slower builds and harder debugging |
| Distroless | Smallest attack surface, but no shell and no package manager. That makes debugging with `docker exec` and the healthcheck harder. It is a reasonable next step once the service is stable |
 
**Same base in both stages:** the virtual environment is created in the build stage and copied into the final stage. Using the same image ensures that Python version, paths and system libraries match, so the copied `.venv` works without changes.
 
**Runtime hardening on top of the base:**
- The process runs as a non-root user (`appuser`, UID 1000).
- A `HEALTHCHECK` lets Docker and Compose know when the API is actually ready, not just started.
 
**Trade-off:** the tag `python:3.12-slim` is not pinned by digest, so the base can change between builds. This is accepted on purpose so that the image picks up upstream security fixes. The Trivy scan (section 5) is the safety net that catches regressions.
 
---
 
## 2. Multi-stage build and caching boundaries
 
The Dockerfile has two stages with distinct responsibilities:
 
### Stage 1 (`build`): produce the environment
 
```dockerfile
COPY --from=ghcr.io/astral-sh/uv:0.9.2 /uv /bin/uv      # pinned tool version
 
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-install-project --no-dev      # (A) dependencies only
 
COPY app/ ./app/
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev                           # (B) the project itself
```
 
The caching boundary is built around **how often each input changes**:
 
| Layer | Invalidated when… | Frequency |
|---|---|---|
| (A) dependencies | `pyproject.toml` or `uv.lock` change | Rare |
| (B) project | any file in `app/` changes | Every code change |
 
Because dependency files are copied and installed **before** the application code, a code change only re-runs step (B). The heavy dependency layer (numpy, onnxruntime, …) is reused from cache. If `app/` were copied first, every code edit would reinstall all dependencies.
 
Additional caching decisions:
- **BuildKit cache mount** (`--mount=type=cache,target=/root/.cache/uv`): uv's download cache survives between builds but is **never written into an image layer**. Even when layer (A) must be rebuilt, packages are not downloaded again.
- **`--frozen`**: installs exactly what `uv.lock` specifies, so builds are reproducible and never silently resolve new versions.
- **`UV_LINK_MODE=copy`**: required because the cache mount and the target directory live on different filesystems, so hard links are not possible.
- **`UV_COMPILE_BYTECODE=1`**: `.pyc` files are compiled at build time, so container start-up does not pay that cost.
 
### Stage 2 (`final`): run the environment
 
The final stage starts from a clean base and copies only the result: `/app` (the virtual environment and application code) and `data/`. The `uv` binary, the uv cache and anything else used only for building **do not reach the final image**.
 
The final stage follows the same rule of ordering by change frequency: system packages and user creation come first (they rarely change), and the application copy comes last.
 
**Benefits:** a smaller image, a smaller attack surface, and faster rebuilds thanks to the caching boundaries.
 
---
 
## 3. Storage persistence
 
A container's writable layer is deleted together with the container. Anything that must survive a `docker compose down` / `up` cycle, or whose recreation is expensive, is stored in a **named volume**.
 
| Volume | Mounted at | What it holds | Why it persists |
|---|---|---|---|
| `qdrant-storage` | `/qdrant/storage` (Qdrant service) | Vector collections and indexes | This is the service's actual data. Losing it means rebuilding the index |
| `hf-cache` | `/home/appuser/.cache/huggingface` (API) | Embedding model files downloaded by `fastembed` | Avoids downloading the model on every container start. Start-up is faster and does not depend on network access to Hugging Face |
| `api-tests` | `/home/appuser/.cache/api-tests` (tests) | Test reports (JUnit XML) | Results stay available after the test container exits (it runs with `--rm`) |
 
**Why named volumes instead of bind mounts:**
- They are managed by Docker and do not depend on the host's directory layout.
- They avoid UID/permission mismatches between the host user and the container's `appuser`. The mount points are created in the Dockerfile with `install -d -o appuser -g appuser`, so a new, empty named volume inherits that ownership and the non-root process can write to it.
 
**What is deliberately not persisted:**
- **Logs.** The application writes to stdout/stderr, which Docker captures (`docker logs`). Log files inside the container would be lost when the container is removed.
- **CI runs.** The pipeline ends with `docker compose --profile test down -v`, which removes the volumes so that every run starts from a clean, reproducible state.
 
**Retrieving test reports:**
```bash
docker run --rm \
  -v verdict-api-docker-exam_api-tests:/data \
  -v "$PWD":/out \
  alpine cp -r /data /out/api-tests
```
 
---
 
## 4. Secret management
 
**Principle:** a secret never lives in the Git repository, the image layers, or plain environment variables.
 
| Where a secret could leak | How it is avoided |
|---|---|
| Git history | `verdict_api_key.txt` is in `.gitignore` and is never committed |
| Image layers | The key is never `COPY`-ed or passed as a build `ARG`. Anyone who pulls an image can inspect all of its layers, including the history of files that were later deleted |
| Environment variables | The key is **not** passed with `environment:`. Environment variables show up in `docker inspect` (`.Config.Env`), in `docker exec <c> env`, and often in crash dumps or logs |
| Hard-coded values | No default key exists in the code or in `docker-compose.yml` |
 
**Design: Compose secrets (file-based).**
The API key is declared as a Compose `secret` that points to `verdict_api_key.txt`. Compose mounts it read-only inside the container as a file under `/run/secrets/`, and only into the services that declare it. The application reads the key from that file at runtime.
 
**Configuration is not a secret.** Values such as `API_URL` and `QDRANT_URL` describe network topology and are not sensitive. They stay as normal environment variables, with defaults in the Compose file (for example `${API_URL:-http://api:8000}`). The `.env` file is only used for Compose interpolation of non-sensitive values. It is not a secret store.
 
**In CI (GitHub Actions):**
- The key is stored as a repository secret (`VERDICT_API_KEY`). It is encrypted by GitHub and masked in logs.
- A step writes it to `verdict_api_key.txt` on the runner with `printf '%s'`, which avoids a trailing newline that would corrupt the key. The file exists only for the duration of the job, on an ephemeral runner.
- Publishing uses the automatically generated `GITHUB_TOKEN`. It is short-lived (it expires when the job ends) and scoped with least privilege: `contents: read`, `packages: write`. The repository-wide default for workflow tokens is read-only, so write access is granted only where a workflow explicitly asks for it.
 
---
 
## 5. Vulnerability scanning: findings and mitigations
 
**Scanner:** Trivy (`aquasecurity/trivy-action`) on the final image `verdict-api:ci`.
 
**Policy:**
- Severities `HIGH` and `CRITICAL` fail the job (`exit-code: 1`). The scan is a **gate**: an image that fails it is never published.
- `ignore-unfixed: true`: vulnerabilities with no available fix are reported but do not block the pipeline, because no action can resolve them yet. The trade-off is that they must be reviewed periodically instead of being forgotten.
- The scan runs **before** the publish step.
 
**Findings (first scan):** 9 HIGH, 0 CRITICAL. All of them were in **Debian OS packages** of the base image. **No vulnerabilities were found in the Python dependencies.**
 
| Package(s) | CVE | Impact | Fixed in |
|---|---|---|---|
| `libc-bin`, `libc6` (glibc) | CVE-2026-136270 | Privilege escalation in AT_SECURE programs | `2.41-12+deb13u6` |
| `libssl3t64`, `openssl`, `openssl-provider-legacy` | CVE-2026-107494 | DoS via unbounded QUIC frame queueing | `3.5.10-1~deb13u1` |
| `libssl3t64`, `openssl`, `openssl-provider-legacy` | CVE-2026-124709 | DoS via memory leak in QUIC stream handling | `3.5.10-1~deb13u1` |
| `libzstd1` | CVE-2026-124851 | Information disclosure via uninitialized buffer | `1.5.7+dfsg-1+deb13u1` |
 
The 9 findings correspond to **4 distinct CVEs** affecting several related packages.
 
**Mitigation:** every finding already had a fixed version in Debian, so the root cause was simply an outdated base layer. The final stage now upgrades system packages in the same layer that installs `curl` and cleans the apt lists:
 
```dockerfile
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```
 
After rebuilding, the scan passes and the image is published.
 
**Approaches deliberately not used:** adding the CVEs to `.trivyignore` or lowering the gate to `CRITICAL` only would have made the job green without removing the vulnerabilities. Suppression is reserved for cases where no fix exists or where a documented analysis shows that the vulnerability does not apply.
 
**Follow-ups:**
- Build with `--pull` so that a cached, outdated base image or apt layer is not reused.
- Pin `trivy-action` to a release or commit SHA instead of `@master`, to reduce supply-chain risk in the pipeline itself.
- Add a scheduled scan (`on: schedule`). New CVEs are published continuously, so an image that was clean at publish time can become vulnerable without any code change.
- Consider replacing `curl` with a Python-based healthcheck. `curl` exists only for the healthcheck, and removing it shrinks the attack surface further.
 