
# Real-Time Financial Transaction Monitoring & Fraud Detection

A real-time financial transaction monitoring platform designed to detect suspicious activities using Apache Kafka and Apache Flink.

## Project Overview

This project aims to build a scalable streaming data pipeline capable of processing financial transactions in real time and identifying potentially fraudulent behavior.

## Architecture

Python Transaction Generator
        |
        v
Apache Kafka (transactions)
        |
        v
Apache Flink (Java)
        |
        v
Fraud Detection Engine
        |
        v
Apache Kafka (fraud-alerts)
        |
        +------> PostgreSQL
        |
        +------> Grafana

## Technologies

- Python
- Java
- Apache Kafka
- Apache Flink
- PostgreSQL
- Grafana
- Docker & Docker Compose
- Git & GitHub

## Fraud Detection Rules

- At least 5 transactions within 1 minute.
- Total transaction amount exceeding 20,000 MAD within 5 minutes.
- Transactions from multiple countries within a short period.
- Unusually high spending compared with customer history.

## Project Status

🚧 Under development.
