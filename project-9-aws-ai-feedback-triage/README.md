# Project 9: AWS AI Feedback Triage

Ingests customer feedback two ways, through an API and through CSV uploads to S3. It scores sentiment, entities and key phrases with Amazon Comprehend, stores the results in DynamoDB, and sends an SNS alert when feedback is labeled `NEGATIVE` or `MIXED` with a negative score of 0.6 or higher. Everything is serverless, built with Terraform, and sized for the AWS Free Tier.

![Architecture](docs/architecture.png)

## What's here

| Path | What it holds |
| --- | --- |
| [`infra/`](infra/) | Terraform root plus modules for the API, Lambda, DynamoDB, S3, IAM and monitoring |
| [`src/ingest_api/handler.py`](src/ingest_api/handler.py) | Lambda behind API Gateway (`POST /feedback`) |
| [`src/s3_batch/handler.py`](src/s3_batch/handler.py) | Lambda triggered by CSV uploads to the incoming bucket |
| [`src/common/util.py`](src/common/util.py) | Shared Comprehend analysis |
| [`tests/test_handlers.py`](tests/test_handlers.py) | Unit test with a stubbed Comprehend client |
| [`docs/README.md`](docs/README.md) | Deploy, test and teardown steps, the data model, alarms and cost guardrails |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Design notes and a Mermaid diagram |

## Evidence

Screenshots from a run on 2025-09-26 (unrelated windows cropped out, account details redacted):

- [api-test.png](docs/screenshots/api-test.png): `POST /feedback` returns Comprehend's analysis (sentiment `NEGATIVE`, key phrases)
- [s3-batch.png](docs/screenshots/s3-batch.png): a CSV-ingested item (`channel: csv`) read back from DynamoDB
- [dynamodb-query.png](docs/screenshots/dynamodb-query.png): an API-ingested item (`channel: api`) read back from DynamoDB
- [sns-alert.png](docs/screenshots/sns-alert.png): the SNS email sent for negative feedback
- [cloudwatch-dashboard.png](docs/screenshots/cloudwatch-dashboard.png): Lambda invocation graphs for both ingestion paths
