FROM python:3.11-slim
WORKDIR /app
COPY . /app
ENV SERVICE_NAME=internal-cron
CMD ["python", "-m", "internal_cron"]
