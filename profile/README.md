# SPARKTradings

Institutional-grade cloud infrastructure for automated trading, orchestration, and financial technology.

SPARK is a modular platform designed to operate algorithmic trading infrastructure at enterprise scale through secure cloud-native services.

---

## Platform Repositories

| Repository | Purpose |
|------------|---------|
| spark_metaapi_sdk | Shared Python SDK used across the SPARK platform |
| spark_backend | Customer API, authentication, administration, analytics |
| spark_cloud_brain | Cloud orchestration, deployment engine and trade routing |
| spark_windows_worker | Windows worker node responsible for MT5 lifecycle |
| spark_mt5_container | MT5 runtime image with SPARK EA |
| spark_frontend | Web dashboard and customer interface |
| spark_infrastructure | Terraform, Packer, CI/CD and deployment automation |

---

## Platform Architecture

```
                Customers
                    │
                    ▼
           SPARK Frontend
                    │
                    ▼
            SPARK Backend
                    │
                    ▼
          SPARK Cloud Brain
           │              │
           ▼              ▼
Windows Workers     Infrastructure
           │
           ▼
      MT5 Containers
```

---

## Technology

- Python
- FastAPI
- Docker
- PostgreSQL
- Redis
- AWS
- MetaTrader 5
- GitHub Actions
- Terraform
- Packer
  

---

## Website

https://sparktradings.com

---

Built and maintained by the SPARK Platform team.
