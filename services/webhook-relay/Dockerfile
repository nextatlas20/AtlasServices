FROM python:3.11-slim
WORKDIR /app
COPY . /app
ENV SERVICE_NAME=webhook-relay
CMD ["python", "-m", "webhook_relay"]
