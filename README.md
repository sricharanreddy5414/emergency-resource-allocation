# Emergency Resource Allocation Platform (ERAP)

A personal serverless project that matches fictional resource requests by type, location, and priority, then records the allocation.

This is not a live emergency-dispatch service and it is not a medical system. The records are fictional. There are no customers and no uptime guarantee.

Portfolio: https://cloud-portfolio.apps.grok.bot/projects/erap

## Deployment status

`docs/phase9-pilot-current-state.md` describes a dev API Gateway stage and a static frontend at `https://main.d3enpe7opotop5.amplifyapp.com`.

Checked at 9:51 AM IST on 29 November 2026. The homepage returned HTTP 200. The HTML title was “ERAP | Emergency Resource Allocation Platform”. The response `Last-Modified` header was 4:07 PM IST on 7 November 2026. This check opened the homepage only. It did not sign in, did not call the API, and did not create or change any AWS resource.

A page response is not a production launch. The older root README status label “AWS Deployment COMPLETE” is not the current description.

## What the code does

A person can create a resource request. Allocation code looks for a matching resource by type and location, applies the priority rules in the handlers, and writes the allocation. Successful allocation and release paths publish an event with Amazon EventBridge.

The handlers do not send email. A search of `src/` on 29 November 2026 found no SNS client. `src/notification_api/` reads and writes DynamoDB. Older drawings that show EventBridge, then SNS, then email are historical.

## Architecture

```text
Browser
  → static frontend in frontend/
  → Amazon API Gateway, as described in the repository docs
  → Python handlers on AWS Lambda
  → Amazon DynamoDB
  → Amazon EventBridge for allocation and release events
```

The frontend includes Cognito sign-in, sign-up, and confirmation code in `frontend/signup-ui.js`. Repository docs say protected API methods use a Cognito authorizer and that a call without authentication receives HTTP 401. This review did not exercise that sign-in.

DynamoDB table names used by `src/allocation/service.py` and `src/auto_release/handler.py`:

- `Resources`
- `EmergencyRequests`
- `Allocations`
- `Deliveries`
- `ResourceStatusHistory`
- `Locations`
- `AuditEvents`
- `RequestTypes`

Some of those names can be overridden with environment variables in the handler. Read the module before changing a table name.

Diagrams in this repository:

- `architecture/architecture.mmd`
- `architecture/architecture-diagram.png`

`docs/architecture.md` still contains the older SNS email drawing. Use the handlers under `src/` as the current description, and treat that drawing as historical.

## Technology

| Piece | Role |
| --- | --- |
| Python | Handlers and tests |
| boto3 | DynamoDB and EventBridge calls |
| AWS Lambda | Runs the handlers |
| Amazon API Gateway | HTTP front described in the docs |
| Amazon DynamoDB | Request, resource, and allocation records |
| Amazon EventBridge | Allocation and release events |
| Amazon Cognito | Frontend sign-in and the documented API authorizer |
| pytest | Test runner listed in `requirements.txt` |

## Project structure

```text
emergency-resource-allocation/
├── architecture/          Diagram source and a rendered PNG
├── frontend/              Static HTML, CSS, and JavaScript
├── src/
│   ├── allocation/
│   ├── auto_release/
│   ├── billing/
│   ├── catalog/
│   ├── exchange/
│   ├── locations/
│   ├── notification_api/
│   ├── organization/
│   ├── public/
│   ├── request/
│   ├── resource/
│   └── shared/
├── tests/
├── docs/
├── infra/
└── requirements.txt
```

The tree also contains `src/reservation_expiry_handler.py`. It is larger than the older three-function drawing. Read the module you are changing.

## Setup

```bash
git clone https://github.com/sricharanreddy5414/emergency-resource-allocation.git
cd emergency-resource-allocation
python -m pip install -r requirements.txt
```

`requirements.txt` pins `boto3`, `botocore`, and `pytest`. The frontend is the static files in `frontend/`. It expects an API base URL for a deployed API Gateway. This README does not add a second live API URL.

## Testing and validation

```bash
python -m pytest
```

On 29 November 2026, 107 Python files under `tests/` defined 1,122 functions named `test_`. That count is a file count. It is not a test run from this review. The older README line “5 passed” is an earlier result and should not be quoted as the current suite.

## Documentation

These notes are still in the repository. They do not replace the source.

- [Database design](docs/database-design.md)
- [Architecture](docs/architecture.md)
- [Testing](docs/testing.md)
- [Cost analysis](docs/cost-analysis.md)
- [Pilot current state](docs/phase9-pilot-current-state.md)

## Limitations

- Fictional data only. Not a medical system and not a dispatch system.
- The homepage check on 29 November 2026 is one dated observation. It is not an uptime promise.
- Python handlers under `src/` do not publish to SNS.
- The older status labels “AWS Deployment COMPLETE” and “Live API Validation COMPLETE” are not the current description.
