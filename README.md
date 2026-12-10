# BuildLab — PC Part Picker

CST4800, Group 1 · Fall 2026

BuildLab helps users browse computer components, compare retailer offers, select parts for a PC build, and check CPU and motherboard socket compatibility. Users can save a build in their browser and download a PDF report.

[Website](https://cst-4800-group1.vercel.app/) | [Jira project](https://cst-4800-group1.atlassian.net/) | [Demo guide](DEMO-TOUR.md)

## Features

- Search, category filters, price sorting and component details across seven categories.
- Select one component per category and calculate an estimated total.
- Live B&H catalog data through ZenRows, with retailer offer links and price lookups.
- CPU/motherboard socket checks for supported AM4, AM5 and LGA1700 models using verified specifications.
- Browser-local build persistence and downloadable PDF build reports.

Socket matching alone does not establish BIOS support, full hardware compatibility, or power and clearance requirements. Unverified sockets remain unknown. A complete 3D visualization is not implemented in this release.

## Project structure

| Directory or file | Purpose |
| --- | --- |
| public/ | Final website: HTML, CSS, JavaScript, socket rules and PDF export |
| api/ | Python catalog API, socket metadata and unit tests |
| backend/ | C++17 sample catalog, HTTP API, validation, data and bundled libraries |
| frontend/ | Separate TypeScript catalog interface and tests |
| tests/ | JavaScript integration and compatibility tests |
| scripts/ | Supporting evidence capture script |
| docs/ | Sprint evidence, data contracts and project notes |
| demo_server.py | Local server for the final website and Python API |
| vercel.json | Hosted website and API routing |
| .github/ | GitHub Actions regression workflow |
| .zenrows/, .vscode/mcp.json | Optional ZenRows development and AI-agent tooling; not required for the application |

The hosted website serves public/ and uses the Python API. The C++ API and TypeScript interface provide a separate local catalog implementation using explicitly labeled sample data.

## Run the final website locally

Requirements: Python 3 (3.12 is used in CI), an authorized ZenRows API key, and internet access for live catalog requests.

From the repository root on macOS/Linux:

```sh
export ZENROWS_API_KEY="your-key"
python3 demo_server.py
```

Windows PowerShell:

```powershell
$env:ZENROWS_API_KEY = "your-key"
python demo_server.py
```

Open http://localhost:8081. The key can alternatively be supplied in the ignored local .zenrows/secrets.json file as {"apiKey": "your-key"}. Never commit a real key. The .env.example file documents the environment variable; this application does not automatically load .env files.

The live catalog requires provider access. Missing credentials, rate limits, or a failed fetch can make live prices unavailable. The separate offline implementation below does not require an API key.

## Run the offline C++ catalog and TypeScript frontend

Requirements: C++17 compiler, Node.js 22 (as in CI), npm.

Compile from the repository root on Linux/macOS:

```sh
g++ -std=c++17 -pthread -Ibackend/include backend/main.cpp backend/catalog/parts_catalog.cpp backend/catalog/sample_catalog.cpp -o /tmp/pc-parts-api
(cd backend && /tmp/pc-parts-api)
```

Windows (MinGW-w64, PowerShell):

```powershell
g++ -std=c++17 -pthread -Ibackend/include backend/main.cpp backend/catalog/parts_catalog.cpp backend/catalog/sample_catalog.cpp -o backend/backend.exe -lws2_32 -lcrypt32
cd backend
.\backend.exe
```

The API listens on port 8080 and reads backend/data/sample_parts.json. Keep it running. In a second terminal, from the repository root:

```sh
cd frontend
npm ci
npm run build
npm start
```

Open http://localhost:3000. This interface uses fictional sample products, prices and inventory for local testing, not live retailer offers.

The C++ executable also supports --catalog and --catalog-json for catalog validation and JSON export.

## Tests

From the repository root:

```sh
python3 -B -m unittest api.test_catalog_prices api.test_catalog_sockets api.test_catalog_rate_limits
node --test tests/*.test.mjs
bash backend/tests/check_catalog.sh
```

For the TypeScript interface and combined frontend tests:

```sh
cd frontend
npm ci
npm run check
npm test
```

Use python instead of python3 on Windows if required. The C++ test script requires Bash, Python and a C++17 compiler. The controlled tests do not need live retailer credentials. See the [November 18 QA report](docs/scrum-17-qa-review-2026-11-18.md) for historical results and remaining acceptance items.

## Deployment and data

Vercel serves the static website in public/ and routes /v1/parts and /api/offers to api/catalog.py. Configure ZENROWS_API_KEY only in the server environment. Prices are estimated and can change; availability is not guaranteed.

Additional documentation:

- [Data integration and health checks](docs/data-integration-and-health-check.md)
- [Socket contract and provenance](docs/live-socket-contract-proposal.md)
- [Compatibility examples](docs/socket-examples.md)
- [SCRUM-22 evidence](docs/scrum-22-evidence.md)
- [SCRUM-24 evidence](docs/scrum-24-evidence.md)

These records describe individual sprint checkpoints, so some earlier sections refer to the former JSON export or older socket behavior. The final website exports PDF reports.

## Credits and development tools

See [credits, third-party dependencies and assistance](docs/credits-and-tools.md). Original team attribution, ticket evidence and commit history remain part of the repository. The December 10 submission-documentation cleanup was AI-assisted; the group should verify its complete assistance disclosure against the course requirements before submission.
