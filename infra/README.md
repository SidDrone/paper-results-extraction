# infra
AWS deployment.

Planned:
- API container on AWS (App Runner or ECS Fargate), PostgreSQL on RDS
- Static front end on S3 + CloudFront
- Scheduled daily ingest (EventBridge → container task)
- GitHub Actions: tests on every PR; deploy on merge to main
