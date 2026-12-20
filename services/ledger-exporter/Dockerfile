FROM python:3.11-slim
WORKDIR /app
COPY . /app
ENV SERVICE_NAME=ledger-exporter
CMD ["python", "-m", "ledger_exporter"]
