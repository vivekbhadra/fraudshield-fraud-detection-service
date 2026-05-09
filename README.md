# FraudShield — Fraud Detection Service

Consumes `TransactionInitiated` events from Kafka, scores each transaction
through a multi-rule weighted engine backed by Redis, and publishes a
`FraudVerdict` (`PASS / REVIEW / BLOCK`) back to Kafka. The Transaction
Service listens for these verdicts and updates transaction status.

> **Part of the FraudShield microservices system.**
> Companion repo:
> [fraudshield-transaction-service](https://github.com/vivekbhadra/fraudshield-transaction-service)
>
> **Deploy the full stack** using `deploy.sh` from the transaction-service repo.

---

## Tech Stack

- Python 3.12 + FastAPI
- PostgreSQL (SQLAlchemy ORM)
- Redis (velocity cache + merchant blacklist)
- Apache Kafka (confluent-kafka)
- Docker / Kubernetes (Minikube)

---

## Repository Structure

```
.
├── app/
│   ├── cache/                  # Redis client
│   ├── db/                     # SQLAlchemy session
│   ├── kafka/                  # Kafka consumer & producer
│   ├── models/                 # ORM models
│   ├── schemas/                # Pydantic schemas
│   └── scoring/
│       ├── engine.py           # Scoring orchestrator
│       └── rules/
│           ├── blacklist.py    # Merchant blacklist (Redis)
│           ├── amount.py       # High-amount anomaly
│           ├── velocity.py     # Transaction frequency
│           ├── new_merchant.py # First-time merchant
│           └── off_hours.py    # Off-hours flag
├── tests/                      # 18 unit tests
├── k8s/
│   ├── 00-namespace-configmap.yaml
│   ├── 01-secrets.yaml
│   ├── 02-kafka.yaml
│   ├── 03-databases.yaml
│   └── fraud-detection.yaml    # Deployment + Service + HPA
├── docker-compose.yml          # Full local stack (both services)
├── FraudShield.postman_collection.json
├── LOCAL_TESTING_GUIDE.md
└── requirements.txt
```

---

## Scoring Rules

| Rule | Trigger | Score |
|------|---------|-------|
| Blacklist | Merchant in Redis blacklist | 100 → instant BLOCK |
| High Amount | Transaction > 3× user's rolling average | 40 |
| Velocity | > 5 transactions within 60s | 40 |
| New Merchant | First transaction with this merchant | 20 |
| Off Hours | Outside 06:00–22:00 | 15 |

Verdict thresholds: `< 30` → PASS · `30–69` → REVIEW · `≥ 70` → BLOCK

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Basic health check |
| GET | `/health/deep` | Redis + Postgres connectivity check |

Swagger UI: `http://localhost:18004/docs` (after port-forward)

---

## Quick Start — Docker Compose

```bash
docker compose up --build
# Transaction Service → http://localhost:8003/docs
# Fraud Detection     → http://localhost:8004/docs
```

See `LOCAL_TESTING_GUIDE.md` for the full test sequence.

---

## Deploying to Minikube

The full-stack deploy script lives in the transaction-service repo. Clone both
repos side by side and run it from the transaction-service repo:

```bash
chmod +x deploy.sh   # in fraudshield-transaction-service
./deploy.sh

# Then access this service:
kubectl port-forward service/fraud-detection-service 18004:8004 -n fraudshield
# http://localhost:18004/docs
```

---

## Running Tests

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
pytest tests/ -v   # expects 18 passing
```

---

## Docker (standalone)

```bash
docker build -t fraudshield-fraud-detection:1.0.2 .
docker run -p 8004:8004 \
  -e DATABASE_URL=postgresql://fraudshield:fraudshield123@localhost:5432/fraud_db \
  -e REDIS_URL=redis://localhost:6379/0 \
  -e KAFKA_BROKER=localhost:9092 \
  fraudshield-fraud-detection:1.0.2
```
