FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
# pip is left unpinned on purpose: always take the latest security fixes.
# hadolint ignore=DL3013
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY main.py .

# Fixed numeric UID: the deploy role gives this user `config.json` on the host,
# the one file the service writes. Nothing else is written at run time.
RUN groupadd --system --gid 10001 app && \
    useradd --system --uid 10001 --gid 10001 --no-create-home app
USER 10001

# No .pyc files: the image is read-only at run time.
ENV CONFIG_PATH=/data/config.json \
    PYTHONDONTWRITEBYTECODE=1

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8081"]
