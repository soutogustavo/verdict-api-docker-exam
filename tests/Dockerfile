FROM python:3.12-slim

RUN pip install --no-cache-dir pytest==8.3.* requests==2.32.*

WORKDIR /tests
COPY tests/ ./

ENTRYPOINT ["pytest", "-v"]