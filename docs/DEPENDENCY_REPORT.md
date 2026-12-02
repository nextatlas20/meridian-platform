# Dependency License Report

Release branch: `release/2026.11`

Services scanned: 6

Distinct packages: 24

## Status Summary

| Status | Count |
| --- | --- |
| APPROVED | 18 |
| RESTRICTED | 2 |
| DENIED | 3 |
| UNKNOWN | 1 |

## Packages

| Package | License | Status | Versions | Services |
| --- | --- | --- | --- | --- |
| celery | BSD-3-Clause | APPROVED | 5.3.6 | ledger, notifications |
| cryptography | Apache-2.0 | APPROVED | 42.0.5 | identity |
| fastapi | MIT | APPROVED | 0.110.0 | checkout, gateway, identity, search |
| gnupg | GPL-3.0-only | DENIED | 0.5.2 | gateway |
| grpcio | Apache-2.0 | APPROVED | 1.62.0 | gateway |
| jinja2 | BSD-3-Clause | APPROVED | 3.1.3 | notifications |
| minio | SSPL-1.0 | DENIED | 7.2.5 | search |
| mysqlclient | GPL-2.0-only | DENIED | 2.2.0 | gateway |
| numpy | BSD-3-Clause | APPROVED | 1.26.4 | search |
| opentelemetry-api | Apache-2.0 | APPROVED | 1.23.0 | gateway |
| orjson | UNKNOWN | UNKNOWN | 3.9.13 | ledger, search |
| pandas | BSD-3-Clause | APPROVED | 2.2.1 | search |
| psycopg2-binary | LGPL-3.0-only | RESTRICTED | 2.9.9 | checkout, ledger |
| pycurl | LGPL-2.1-only | RESTRICTED | 7.45.2 | ledger |
| pydantic | MIT | APPROVED | 2.6.4 | checkout, identity, ledger |
| pyjwt | MIT | APPROVED | 2.8.0 | gateway, identity |
| redis | MIT | APPROVED | 5.0.1 | ledger, notifications |
| requests | Apache-2.0 | APPROVED | 2.31.0, 2.32.3 | checkout, gateway, identity, notifications |
| sqlalchemy | MIT | APPROVED | 2.0.25 | ledger |
| starlette | BSD-3-Clause | APPROVED | 0.36.3 | gateway |
| stripe | MIT | APPROVED | 7.4.0 | checkout |
| tantivy | MIT | APPROVED | 0.22.0 | search |
| urllib3 | MIT | APPROVED | 2.2.1 | identity |
| uvicorn | BSD-3-Clause | APPROVED | 0.27.1 | checkout, gateway |

## Blockers

- gnupg
- minio
- mysqlclient
- orjson
