<p align="center">

  <strong>CareLink Ledger</strong><br>

  <em>A Decentralized Trust Infrastructure for Interoperable Healthcare Data Ecosystems</em>

</p>



<p align="center">

  A B.Tech final-year research prototype for controlled healthcare-record access and interoperability across heterogeneous ledgers.

</p>



<p align="center">

  <img src="https://img.shields.io/badge/status-research%20prototype-orange" alt="Status: research prototype">

  <img src="https://img.shields.io/badge/networks-Ethereum%20%7C%20Polygon%20%7C%20Fabric-6f42c1" alt="Networks: Ethereum, Polygon and Fabric">

  <img src="https://img.shields.io/badge/storage-IPFS%20%2B%20AES--GCM-159957" alt="Storage: IPFS and AES-GCM encryption">

  <img src="https://img.shields.io/badge/health%20data-HL7%20FHIR%20R4-007ec6" alt="Health data: HL7 FHIR R4">

  <img src="https://img.shields.io/badge/identity-Veramo%20SSI-7057ff" alt="Identity: Veramo SSI">

  <img src="https://img.shields.io/badge/frontend-React%20%2B%20TypeScript-3178c6" alt="Frontend: React and TypeScript">

  <img src="https://img.shields.io/badge/backend-Express%20%2B%20TypeScript-3178c6" alt="Backend: Express and TypeScript">

  <img src="https://img.shields.io/badge/analytics-FastAPI%20%2B%20Python-009688" alt="Analytics: FastAPI and Python">

</p>



<p align="center">

  Department of Computer Engineering · K. K. Wagh Institute of Engineering Education and Research, Nashik

</p>



<p align="center">

  <img src="CareLink-Frontend/public/1.jpeg" alt="CareLink Ledger landing page with a connected-healthcare headline" width="900">

</p>

<p align="center"><em>Landing page screenshot supplied with the project. Its promotional metric tiles are not measured results and are not claims made by this README; replace or crop this image before public release.</em></p>



_>&#x20;_**Prototype notice:**_&#x20;CareLink Ledger is a research prototype for academic evaluation. It is not a clinical system and is not production-ready. It has not been validated for clinical use or certified as HIPAA- or GDPR-compliant._



## Table of Contents



1. [Overview](#overview)

2. [Problem Statement and Motivation](#problem-statement-and-motivation)

3. [Objectives](#objectives)

4. [Key Features](#key-features)

5. [System Architecture](#system-architecture)

6. [Technology Stack](#technology-stack)

7. [Repository Structure](#repository-structure)

8. [Getting Started](#getting-started)

9. [Service Ports](#service-ports)

10. [Backend API Reference](#backend-api-reference)

11. [Core Algorithms](#core-algorithms)

12. [Analytics and FHIR Pipeline](#analytics-and-fhir-pipeline)

13. [User Guide with Screenshots](#user-guide-with-screenshots)

14. [Experimental Results](#experimental-results)

15. [Security Model and Trust Boundaries](#security-model-and-trust-boundaries)

16. [Troubleshooting](#troubleshooting)

17. [Limitations](#limitations)

18. [Future Work](#future-work)

19. [SDG Alignment](#sdg-alignment)

20. [Documentation](#documentation)

21. [Project Team](#project-team)

22. [Citation](#citation)

23. [License](#license)



## Overview



CareLink Ledger explores how healthcare records can be represented across systems that use different storage and ledger technologies. It separates encrypted clinical-file storage from integrity metadata and access-control state: the file is encrypted by the backend before being uploaded to IPFS, while record identifiers, content addresses, ciphertext digests, permissions, versions, and audit events are handled by the relevant ledger and application services.



The prototype connects Ethereum Sepolia, Polygon Amoy, and a locally operated Hyperledger Fabric network. It also includes a Python analytics service that profiles and validates tabular datasets and can transform supported data into HL7 FHIR R4 resources. Identity and role authorization use a Veramo-based SSI layer.



### What the prototype addresses



| Challenge | Prototype approach | Boundary |

|---|---|---|

| Fragmented healthcare systems | A common application path coordinates EVM networks and Fabric. | The relay is application-operated and asynchronous. |

| Large or sensitive clinical files | Encrypt the payload before sending ciphertext to IPFS; keep the CID and digest as metadata. | IPFS content addressing is not access control; confidentiality depends on encryption and key handling. |

| Integrity checks | Compare a SHA-256 digest of retrieved ciphertext with the stored digest before decrypting. | A digest does not establish that the source data is clinically correct. |

| Role and record access | Backend authorization, SSI presentation checks, and ledger access-control state. | The prototype is not a formal proof of authorization correctness. |

| Inconsistent dataset formats | Ingest CSV, XLSX, XLS, and JSON, validate/map data, then build FHIR R4 bundles. | The output depends on the source data and mapping/validation rules. |



_>&#x20;_**Research prototype — not for clinical use.**_&#x20;The current implementation is a demonstrator, not a medical-record system suitable for hospitals or patients. Do not upload real patient data._



## Problem Statement and Motivation



Healthcare records are commonly distributed across institution-specific systems. This can contribute to vendor lock-in, repeated examinations, availability risks, and difficulty verifying records shared between organizations. Ledger deployments can also remain isolated: for example, one participant may use Fabric while another uses an EVM network.



**Research question:** How can an integrated decentralized architecture provide verifiable integrity, fine-grained access control, scalable storage, and semantic normalization while enabling event-driven synchronization across heterogeneous blockchains without incurring transaction overhead?



The project is motivated by four research gaps:



1. **Separated components:** storage, identity, analytics, and ledger demonstrations are often evaluated independently rather than as one end-to-end pipeline.

2. **Network isolation:** independently deployed ledgers do not automatically share compatible record state.

3. **Storage/verification conflation:** clinical payloads are often treated as if they should be stored directly on a ledger, rather than separating payload storage from verifiable references.

4. **Limited reproducibility:** multi-layer systems need reproducible benchmarks that distinguish storage, ledger, and relay measurements.



CareLink Ledger is an implementation study of one possible architecture. It does not claim that blockchain alone solves these problems or removes the need for institutional governance.



## Objectives



- Separate encrypted clinical payloads from on-chain metadata and access state.

- Exercise record creation, retrieval, permission, and audit flows through EVM contracts and Fabric chaincode.

- Explore event-driven synchronization across Ethereum, Polygon, and Fabric.

- Use SSI-based identity and role credentials in authorization flows.

- Convert supported structured datasets into validated FHIR R4 resources.

- Measure selected prototype operations and document the limitations of those measurements.



## Key Features



### Security and privacy mechanisms



- AES-256-GCM encryption is applied to record bytes in the backend before IPFS upload.

- SHA-256 digests are computed over the encrypted bytes that are uploaded.

- Retrieval checks the encrypted-file digest before attempting authenticated decryption.

- Medical-record encryption keys are wrapped using an application secret and persisted as encrypted key records in MongoDB.

- Access checks combine backend authorization, selected SSI presentation checks, and ledger state where those flows are implemented.



These are implementation mechanisms, not a security certification or guarantee against a compromised backend, leaked application secret, misconfiguration, or authorized user misuse.



### Self-sovereign identity



- The backend integrates Veramo with `did:key` identifiers.

- Role credentials and verifiable-presentation flows are used by identity and record-authorization routes.

- Wallet login uses a backend-issued challenge signed in MetaMask. The signature authenticates the wallet challenge; it is **not** a blockchain transaction.



### Blockchain layer



- Solidity contracts are maintained in separate Ethereum and Polygon workspaces. The contract set includes `AccessControl`, `PatientRegistry`, `DoctorRegistry`, `HospitalRegistry`, `AuditLog`, and `MedicalRecord`.

- Ethereum configuration includes Sepolia, Polygon configuration includes Amoy, and local Hardhat networks are configured for development.

- Fabric uses Go chaincode (`CareLinkContract`) and a local Fabric 2.5 network. Fabric is not an EVM chain.

- Record metadata includes a content address, ciphertext hash, category, version, and audit-related state.

- Contract logic includes duplicate-record checks keyed by patient and file hash, expected-version checks for updates, and grant/revoke and view/download audit events.



### Cross-ledger relay



- Backend event synchronizers are configured for six directions: Ethereum ↔ Polygon, Ethereum ↔ Fabric, and Polygon ↔ Fabric.

- Relay messages carry identifiers/nonces and are recorded through the cross-chain audit repository.

- Relay-originated destination events are guarded against re-relaying.

- Synchronization is asynchronous. A source transaction being confirmed does not mean its destination transaction has completed.



### FHIR interoperability and analytics



- The analytics pipeline accepts CSV, XLSX, XLS, and JSON uploads.

- It profiles datasets, maps source columns, validates rows, quarantines invalid data, and constructs FHIR R4 `Patient`, `Observation`, and `Condition` resources where the input supports those mappings.

- The service exposes schema/mapping and full-analysis endpoints; the backend also provides authenticated analytics routes.

- A HAPI FHIR server is included in the Docker setup as a separate service.



### Application roles



The frontend contains role-oriented areas for **Patient**, **Doctor**, **Hospital**, and **Admin**. The degree of backend integration varies by screen and workflow; the UI is not evidence that every workflow is complete.



## System Architecture



An architecture image from the research paper/Blackbook was not present in the repository. The diagram below is a source-based overview; it is not a substitute for a reviewed deployment architecture.



*<!-- TODO: missing screenshot architecture diagram -->*



```mermaid

flowchart LR

    U[Patient / Doctor / Hospital / Admin]

    UI[React + TypeScript frontend]

    API[Express + TypeScript backend]

    SSI[Veramo SSI identity and presentation checks]

    DB[(MongoDB metadata, sessions and wrapped keys)]

    IPFS[(IPFS Kubo encrypted file content)]

    EVM1[Ethereum Sepolia contracts]

    EVM2[Polygon Amoy contracts]

    FAB[Hyperledger Fabric 2.5<br/>Go chaincode and carelinkchannel]

    RELAY[Backend event synchronizers<br/>application-level relay]

    ANA[FastAPI analytics and FHIR pipeline]

    HAPI[HAPI FHIR server]



    U --> UI

    UI --> API

    API --> SSI

    API --> DB

    API --> IPFS

    API --> EVM1

    API --> EVM2

    API --> FAB

    EVM1 <--> RELAY

    EVM2 <--> RELAY

    FAB <--> RELAY

    UI --> ANA

    API --> ANA

    ANA --> HAPI

```



### Doctor EVM upload sequence



This sequence describes the prepare-and-confirm record-creation path. MetaMask signs/submits the transaction from the doctor’s wallet; the backend prepares data and later verifies/records the result.



```mermaid

sequenceDiagram

    actor Doctor

    participant UI as CareLink frontend

    participant API as Backend API

    participant SSI as SSI authorization

    participant IPFS as IPFS

    participant Wallet as MetaMask

    participant Chain as EVM contract

    participant DB as MongoDB

    Doctor->>UI: Select patient, category and file

    UI->>API: POST /api/medical-records/prepare

    API->>SSI: Validate doctor identity/authorization

    API->>API: Encrypt bytes and compute ciphertext SHA-256

    API->>IPFS: Upload encrypted bytes and obtain CID

    API-->>UI: Prepared transaction data

    UI->>Wallet: Request transaction signature

    Wallet->>Chain: Submit doctor-signed transaction

    Chain-->>Wallet: Transaction receipt

    UI->>API: POST /api/medical-records/confirm with transaction details

    API->>Chain: Verify transaction/record state

    API->>DB: Persist record metadata and status

    API-->>UI: Confirmation response

    Chain-->>API: Emit event for asynchronous relay

```



### Record lifecycle



1. **Authenticate and authorize:** connect a wallet, complete the challenge signature, and satisfy route-specific role/SSI checks.

2. **Protect and store the payload:** encrypt file bytes with AES-256-GCM, hash the ciphertext with SHA-256, then upload and pin the ciphertext to IPFS to obtain a CID.

3. **Register or prepare state:** for a doctor EVM upload, prepare transaction data, obtain the doctor’s wallet signature, and confirm the resulting transaction. Fabric uploads use the Fabric Gateway flow. Patient storage-only uploads are represented with `not_anchored` status and do not imply a ledger registration.

4. **Retrieve:** perform applicable identity/permission checks, read the record metadata, fetch ciphertext from IPFS, compare its SHA-256 digest, and decrypt only after integrity verification.



### Trust boundaries



| Boundary | Component and responsibility | Important limitation |

|---|---|---|

| Payload | Backend encryption service and IPFS storage | IPFS provides addressing and retrieval, not confidentiality or authorization. |

| Authorization | Backend routes/services, SSI checks, EVM contracts, and Fabric chaincode | Correctness depends on configured identities, secrets, deployed code, and policy. |

| Key management | Backend wrapping secret plus MongoDB encrypted-key records | MongoDB persistence does not remove reliance on a stable, protected wrapping secret. |

| Relay | Backend event synchronizers and adapters | Trusted application component; not a trustless light-client bridge or atomic cross-chain protocol. |

| Analytics | Python ingestion, mapping, validation, and FHIR serialization | Output is only as valid as the data and configured transformations. |



### What the relay is—and is not



The relay is an application-level component in the backend. It observes source-ledger events and submits corresponding state changes through destination adapters. The current code configures six source/destination synchronizers and persists relay audit state.



It does **not** provide trustless light-client verification, atomic cross-chain transactions, or an all-or-nothing guarantee across chains. Relay completion is asynchronous, and source confirmation alone is not proof of destination completion. Production-grade restart, reorganization, and fault-recovery behavior still requires further evaluation.



## Technology Stack



| Layer | Technologies in the repository |

|---|---|

| Web UI | React, TypeScript, Vite, Tailwind CSS, React Router |

| Desktop support | Electron entry points and Vite/Electron scripts in `CareLink-Frontend/` |

| API backend | Node.js, Express 5, TypeScript, JWT, ethers.js |

| Persistence | MongoDB/Mongoose; SQLite-backed Veramo data store dependencies |

| File storage | IPFS Kubo; optional Pinata client configuration |

| EVM contracts | Solidity 0.8.28, Hardhat 3, ethers.js |

| Permissioned ledger | Hyperledger Fabric 2.5.16 network images and Go chaincode |

| Identity | Veramo, `did:key`, W3C credential/presentation libraries |

| Analytics | Python, FastAPI, Pandas, Pydantic, Uvicorn, `fhir.resources` |

| FHIR service | HAPI FHIR Docker image and project resources/configuration |

| Local infrastructure | Docker Compose |

| Wallet | MetaMask browser extension |



### Project scripts



| Package | Script | Effect |

|---|---|---|

| Root | `dev:backend` | Runs the backend development script. |

| Root | `dev:analytics` | Starts the analytics service with Uvicorn reload on port 8000. |

| Root | `test:backend` | Runs the backend Jest suite. |

| Root | `build:backend` | Compiles the backend TypeScript. |

| Root | `test:evm` | Invokes the EVM package test script. |

| Root | `compose:up` / `compose:down` | Starts/stops the root Compose stack. |

| Backend | `dev`, `build`, `start`, `test`, `test:watch`, `test:coverage` | Backend development, build, runtime, and Jest scripts. |

| Frontend | `dev`, `build`, `preview`, `lint`, `electron`, `dev:electron` | Vite, lint, and Electron scripts. |

| Polygon | `compile`, `test`, `test:contracts`, `test:security`, `test:integration`, `deploy:amoy` | Polygon Hardhat workflows. |

| Ethereum | `test` | Currently exits with “no test specified”; it is not an implemented test runner. |

| Bridge package | `dev`, `build`, `test` | Currently placeholder scripts; runtime implementation is marked planned in the package. |



## Repository Structure



The following is a curated view of actual project directories through approximately three levels. Generated outputs, local environments, backups, and ignored files are omitted.



```text

.

├── CareLink-Frontend/

│   ├── electron/

│   ├── public/                         # 1.jpeg through 10.jpeg and static assets

│   ├── scripts/

│   └── src/

│       ├── api/ auth/ components/ config/ routes/

│       └── pages/{admin,auth,doctor,hospital,patient,...}/

├── analytics/

│   ├── app/{api,common,core,fhir,ingestion,mapping,models,registry,

│   │        schemas,services,utils,validation}/

│   ├── notebooks/

│   ├── test_data/

│   └── tests/

├── backend/

│   ├── scripts/

│   └── src/

│       ├── analytics/ blockchain/ config/ controllers/ fhir/ interfaces/

│       ├── ipfs/ middleware/ models/ repositories/ routes/ services/

│       ├── ssi/ types/ utils/ validators/

│       └── tests/

├── blockchain/

│   ├── evm/{contracts,ignition,scripts,test}/

│   ├── fabric/{chaincode,network}/

│   └── polygon/{contracts,deploy,ignition,scripts,test}/

├── bridge/

│   ├── scripts/

│   ├── src/{adapters,config,contracts,events,listeners,relayers,services,

│   │       types,utils,validators}/

│   └── test/

├── configs/                            # service and infrastructure configs

├── dataset/                            # raw, synthetic, processed and sample data

├── docs/                               # documentation placeholders and README

├── fhir/                               # HAPI FHIR resources, config and tests

├── generator/                          # dataset/template generation utilities

├── metrics/

│   └── results/                        # EVM benchmark CSVs

├── scripts/                            # build, deploy, dev, maintenance and test

├── wallet/                             # local wallet/test artifacts; ignored

├── docker-compose.yml

├── package.json

└── README.md

```



**Repository naming note:** the active React application is `CareLink-Frontend/`. The root `package.json` workspace list refers to a `frontend` directory that is not present in this checkout; use the explicit `CareLink-Frontend` path for frontend commands.



## Getting Started



### Prerequisites



| Requirement | Notes |

|---|---|

| OS | Ubuntu or WSL2 is the documented local-development target. |

| Docker | Docker Desktop/Engine must be running for MongoDB, IPFS, FHIR, and Fabric services. |

| Node.js and npm | Use versions compatible with the checked-in lockfiles. The manifests do not declare a single required Node version. |

| Python | Python 3 with `venv` and `pip` for the analytics service. |

| MetaMask | Browser extension for wallet challenge signing and EVM transactions. |

| Test funds | Sepolia ETH and Polygon Amoy test tokens for EVM transaction flows. |

| Memory | 8 GB minimum; 16 GB preferred for the local multi-service setup. |

| Storage | Allow at least 20 GB for Docker images, chain data, dependencies, and test files. |



### Clone and install dependencies



```bash

git clone https://github.com/Dhruvesh05/CareLink-Ledger.git carelink

cd carelink

npm --prefix backend ci

npm --prefix CareLink-Frontend ci

```



Create and populate local environment files. Do not commit populated `.env` files or private keys.



```bash

cp .env.example .env

cp backend/.env.example backend/.env


python3 -m venv analytics/.venv

source analytics/.venv/bin/activate

pip install -r analytics/requirements.txt

```



The backend requires configuration for MongoDB, JWT signing, network providers/contracts, Fabric, and record-key wrapping. The source also requires `MEDICAL_RECORD_KEY_ENCRYPTION_SECRET` to be at least 32 characters; keep the same private value across restarts and backups. Never use a public example value as a production secret.



Environment variable **names** referenced by the examples/source include:



| Service | Names |

|---|---|

| Backend runtime and API | `NODE_ENV`, `PORT`, `MONGODB_URI`, `JWT_SECRET`, `CORS_ORIGINS`, `ANALYTICS_BASE_URL`, `ANALYTICS_TIMEOUT_MS`, `ANALYTICS_UPLOAD_MAX_BYTES`, `CARELINK_ISSUER_DID` |

| Record key handling | `MEDICAL_RECORD_KEY_ENCRYPTION_SECRET` |

| Ethereum | `BLOCKCHAIN_PROVIDER`, `ETHEREUM_NETWORK`, `ETHEREUM_RPC`, `ALCHEMY_SEPOLIA_URL`, `ACCESS_CONTROL_ADDRESS`, `PATIENT_REGISTRY_ADDRESS`, `DOCTOR_REGISTRY_ADDRESS`, `HOSPITAL_REGISTRY_ADDRESS`, `AUDIT_LOG_ADDRESS`, `MEDICAL_RECORD_ADDRESS` |

| Polygon | `POLYGON_NETWORK`, `POLYGON_RPC`, `ALCHEMY_AMOY_URL`, `POLYGON_ACCESS_CONTROL_ADDRESS`, `POLYGON_PATIENT_REGISTRY_ADDRESS`, `POLYGON_DOCTOR_REGISTRY_ADDRESS`, `POLYGON_HOSPITAL_REGISTRY_ADDRESS`, `POLYGON_AUDIT_LOG_ADDRESS`, `POLYGON_MEDICAL_RECORD_ADDRESS` |

| Deployment and wallet tooling | `PRIVATE_KEY`, `ETHERSCAN_API_KEY`, `POLYGONSCAN_API_KEY` |

| IPFS / Pinata | `IPFS_HOST`, `IPFS_PORT`, `IPFS_PROTOCOL`, `IPFS_TIMEOUT_MS`, `IPFS_MAX_UPLOAD_SIZE_BYTES`, `IPFS_ALLOWED_MIME_TYPES`, `PINATA_API_KEY`, `PINATA_SECRET_KEY`, `PINATA_JWT`, `PINATA_GATEWAY_URL` |

| SSI | `SSI_DATABASE`, `SSI_SECRET_KEY`, `DID_NETWORK` |

| FHIR | `FHIR_SERVER_URL` |

| Fabric | `FABRIC_CHANNEL`, `FABRIC_CHAINCODE`, `FABRIC_MSP`, `FABRIC_PEER_ENDPOINT`, `FABRIC_PEER_HOST_ALIAS`, `FABRIC_TLS_CERT_PATH`, `FABRIC_CERT_PATH`, `FABRIC_KEY_PATH` |

| Frontend | `VITE_API_BASE_URL`, `VITE_IPFS_GATEWAY_URL` |



`backend/.env.example` is the canonical starting point for the backend. The backend defaults to port `5000`, while the documented host-based startup command explicitly overrides it to `5002`. The Vite development proxy also targets `http://127.0.0.1:5002`. For this four-terminal workflow, leave `VITE_API_BASE_URL` unset so frontend requests use the `/api` proxy, or set it explicitly to `http://localhost:5002/api`. Do not copy the frontend example value (`http://localhost:5000/api`) unchanged into this workflow. The backend sample uses `FABRIC_PEER_ENDPOINT=127.0.0.1:7051` for the documented host-to-peer setup.



### Local startup: four terminals



These commands follow the supplied user manual. The Docker containers and Fabric network must already have been provisioned; routine startup should not rerun Fabric initialization or redeploy chaincode/contracts.



#### Terminal 1 — infrastructure and Fabric



```bash

cd ~/carelink

docker start carelink-mongo carelink-ipfs carelink-fhir

docker start orderer.carelink.com

docker start peer0.carelink.com

docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'

```



#### Terminal 2 — analytics



```bash

cd ~/carelink/analytics

source .venv/bin/activate

uvicorn main:app --host 0.0.0.0 --port 8000

```



In another shell, check the service:



```bash

curl http://127.0.0.1:8000/health

```



Expected response:



```json

{"status":"healthy"}

```



#### Terminal 3 — backend



```bash

cd ~/carelink/backend

ANALYTICS_BASE_URL=http://127.0.0.1:8000 PORT=5002 npm run dev

```



Check backend liveness and readiness:



```bash

curl http://127.0.0.1:5002/health

curl http://127.0.0.1:5002/api/health/ready

```



#### Terminal 4 — frontend



```bash

cd ~/carelink/CareLink-Frontend

npm run dev

```



Open [http://localhost:4173](http://localhost:4173). Keep all four terminals running while using the local application.



### Important local-development notes



- Keep Docker Desktop/Engine running while using the local Fabric, IPFS, MongoDB, and FHIR services.

- Do **not** start the legacy Docker backend container `carelink-backend` on port 5000 for this manual flow.

- Use frontend port **4173**; do not switch to 4174.

- Keep `FABRIC_PEER_ENDPOINT=127.0.0.1:7051` and `FABRIC_PEER_HOST_ALIAS=peer0.carelink.com` in `backend/.env` for the documented host-to-peer TLS setup.

- The peer’s TLS certificate paths and Fabric identity files must exist locally; do not publish their private contents.

- The backend defaults to `PORT=5000`; the documented manual command overrides it with `PORT=5002` because the Vite proxy targets port 5002.

- The root Compose file also defines a backend container on port 5000. The four-terminal manual flow starts the backend on the host instead.



### Fabric peer recovery



For the reported stale Docker socket bind-mount issue (`failed to create shim task / error mounting docker.sock / not a directory`), recreate only the peer container:



```bash

cd ~/carelink

docker compose -f blockchain/fabric/network/compose/docker-compose.yaml up -d --no-deps --force-recreate peer0.carelink.com

docker ps -a --filter name=peer0.carelink.com

docker logs --tail 60 peer0.carelink.com

nc -vz 127.0.0.1 7051

```



After recovery, verify that `carelinkchannel` opens and the application can query the chaincode.



**Never** run `docker compose down -v`, delete Fabric volumes, run Fabric initialization scripts during routine startup, or redeploy contracts/chaincode just to recover a peer. Those actions can destroy local ledger state or create avoidable network/deployment drift.



## Service Ports



| Service | Local port | Notes |

|---|---:|---|

| React/Vite frontend | 4173 | Vite dev and preview scripts. |

| Backend API | 5002 (manual workflow) | Backend default is 5000; the host startup command overrides it to 5002. |

| Analytics API | 8000 | FastAPI/Uvicorn. |

| HAPI FHIR | 8090 | Host mapping to container port 8080. |

| MongoDB | 27017 | Local Compose mapping. |

| IPFS API | 5001 | Kubo API; keep access local/trusted. |

| IPFS Gateway | 8080 | Kubo HTTP gateway. |

| Fabric orderer | 7050 | Local orderer endpoint. |

| Fabric peer | 7051 | Peer endpoint. |

| Fabric chaincode | 7052 | Peer chaincode listener. |



## Backend API Reference



Backend routes are mounted under `/api`. The table lists primary routes verified in the current Express route definitions; authentication and role/SSI requirements vary by route.



| Method | Path | Purpose |

|---|---|---|

| `GET` | `/api/auth/status` | Read wallet/session authentication status. |

| `POST` | `/api/auth/challenge` | Request a wallet-signing challenge. |

| `POST` | `/api/auth/verify` | Verify a signed challenge and establish the application session. |

| `POST` | `/api/identity/did` | Create or load the authenticated user DID. |

| `GET` | `/api/identity/did` | Retrieve the authenticated user DID. |

| `POST` | `/api/identity/authorization-challenge` | Create an SSI authorization challenge. |

| `POST` | `/api/identity/authorization-presentation` | Create an authorization presentation. |

| `POST` | `/api/identity/authorization` | Perform role/credential authorization. |

| `POST` | `/api/medical-records/prepare` | Prepare a doctor EVM record upload and transaction. |

| `POST` | `/api/medical-records/confirm` | Confirm a doctor-submitted EVM transaction. |

| `POST` | `/api/medical-records/patient-upload` | Store an encrypted patient upload with `not_anchored` status. |

| `GET` | `/api/medical-records/:recordId` | Read medical-record metadata by ID. |

| `GET` / `POST` | `/api/medical-records/:recordId/content` | Retrieve authorized record content. |

| `GET` | `/api/medical-records/view/:recordId` | View record information through the dedicated route. |

| `PUT` | `/api/medical-records/update` | Update a record through the configured EVM flow. |

| `DELETE` | `/api/medical-records/:recordId` | Deactivate a record. |

| `POST` | `/api/medical-records/grant` | Grant record access. |

| `POST` | `/api/medical-records/revoke` | Revoke record access. |

| `POST` | `/api/fabric/medical-records` | Create a Fabric medical record. |

| `GET` | `/api/fabric/medical-records/mine` | List the authenticated patient’s Fabric records. |

| `POST` | `/api/fabric/medical-records/:recordId/content` | Retrieve authorized Fabric record content. |

| `POST` | `/api/analytics/analyze` | Submit an analytics dataset through the backend. |

| `GET` | `/api/health/` | Backend liveness route. |

| `GET` | `/api/health/ready` | Backend readiness route. |



The FastAPI service separately exposes `GET /`, `GET /health`, `POST /analytics/analyze`, and `POST /analytics/map`. These service routes are distinct from the authenticated backend routes.



## Core Algorithms



| Algorithm / flow | Summary | Key checks and failure behavior |

|---|---|---|

| Encrypted storage and ledger registration | Generate a managed record key; encrypt bytes with AES-256-GCM; compute SHA-256 over ciphertext; upload ciphertext to IPFS; prepare or create ledger state. | If upload/registration fails before a record is committed, attempt to unpin the unused CID. On metadata persistence failure after ledger commitment, attempt record deactivation and surface the persistence error. |

| On-chain authorization and state transition | Contract/chaincode operations track record state, access grants, and audit actions such as create, update, grant, revoke, view, and download. | EVM record creation rejects duplicate patient/file-hash pairs; update flows check expected versions and increment version state. |

| Event-driven ledger synchronization | Read source events, construct messages with source/destination, event identity/nonce, and payload hash, then call a destination adapter. | Audit repository tracks message state and deduplicates messages; synchronizers avoid re-relaying known bridge-originated destination transactions. Delivery remains asynchronous. |

| SSI-gated content retrieval | Authenticate, apply route/role/SSI and record-access checks, load ledger/metadata, fetch encrypted bytes from IPFS, validate ciphertext digest, then decrypt. | Reject unauthorized reads and fail integrity verification before decrypting. |

| Dataset validation and FHIR generation | Ingest supported file types, profile schema, map source columns, canonicalize and validate rows, quarantine invalid rows, then map eligible content into FHIR R4 resources and bundles. | Unsupported/empty uploads and malformed rows are reported; a quality score is returned with validation details. |



## Analytics and FHIR Pipeline



The analytics service implements upload ingestion, schema profiling, source-to-canonical field mapping, validation, and FHIR transformation.



```mermaid

flowchart LR

    A[CSV / XLSX / XLS / JSON upload] --> B[Ingestion and dataframe]

    B --> C[Schema profile and statistics]

    C --> D[Source-field mapping]

    D --> E[Canonical transformation]

    E --> F[Validation and quality score]

    F -->|valid rows| G[Patient / Observation / Condition mapping]

    F -->|invalid rows| H[Quarantine and validation details]

    G --> I[FHIR R4 Bundle output]

    I --> J[Backend handoff / UI results]

```



Supported upload types, verified by the analytics loader: **CSV**, **XLSX**, **XLS**, and **JSON**. PDF is not accepted by this dataset pipeline. FHIR output includes `Patient`, `Observation`, and `Condition` resource types where source fields permit.



<p align="center">

  <img src="CareLink-Frontend/public/8.jpeg" alt="Analytics workspace showing processing results for a synthetic dataset" width="900">

</p>

<p align="center"><em>Analytics workspace screenshot. The visible quality score and row counts describe this captured synthetic dataset, not a general accuracy guarantee.</em></p>



<p align="center">

  <img src="CareLink-Frontend/public/9.jpeg" alt="Analytics FHIR Output tab displaying generated JSON Bundle resources" width="900">

</p>

<p align="center"><em>FHIR Output tab showing a sample Bundle response.</em></p>



The field-mapping and schema screenshots described in the manual are not present in the available image set; see the missing-image notes in the user guide.



*<!-- TODO: missing screenshot analytics Schema tab -->*



## User Guide with Screenshots



| Role | Intended area | Scope shown in the current application |

|---|---|---|

| Patient | Personal dashboard, records, storage-only uploads, and access requests | Patient-facing routes and pages are present. Patient storage-only uploads are marked `not_anchored`. |

| Doctor | Patient access, authorized records, and EVM/Fabric uploads | EVM prepare-and-confirm and Fabric upload routes exist; network and identity prerequisites apply. |

| Hospital | Organization and hospital operations | Hospital-oriented pages and backend routes are present; use only the permissions actually assigned to the account. |

| Admin | Governance, account metadata, audit, monitoring, and analytics | Admin routes include user, audit, cross-chain, report, monitoring, and IPFS metadata endpoints. |



### Login and wallet authentication



1. Connect MetaMask from the login flow.

2. Request an authentication challenge from the backend.

3. Sign the challenge in MetaMask and submit the signature for verification.

4. Continue with the application session and any required SSI identity/authorization step.



Challenge signing is an authentication signature, **not** an on-chain transaction. A later EVM record upload is a separate transaction signed by the doctor’s wallet.



*<!-- TODO: missing screenshot role selection page -->*

*<!-- TODO: missing screenshot login with MetaMask connected -->*

*<!-- TODO: missing screenshot MetaMask signature request -->*



### Patient



- Review dashboard and record summaries.

- Upload a personal record through the storage-only patient-upload route. The file is encrypted and placed in IPFS, but this path does not anchor it to a ledger; the API reports `not_anchored`.

- Use Access Management to review or manage available requests and permissions. The UI/API includes `READ_ONLY` and `COMMENT_ONLY` permission types, with request approval and grant/revoke flows; route-level access checks still apply.

- Content retrieval should follow the authorization, hash-verification, and decryption flow described above.



*<!-- TODO: missing screenshot patient dashboard -->*

*<!-- TODO: missing screenshot patient medical records list -->*

*<!-- TODO: missing screenshot patient upload with file picker -->*

*<!-- TODO: missing screenshot access management -->*



### Doctor



#### EVM upload



The doctor EVM path uses a prepare-and-confirm sequence:



1. **Prepare:** backend validates the doctor, patient, file, and requested metadata; encrypts the file; uploads ciphertext to IPFS; and returns transaction data.

2. **Sign and submit:** the doctor reviews and signs the blockchain transaction in MetaMask on the selected EVM network.

3. **Confirm:** the frontend submits transaction details to the backend, which verifies the transaction and persists the resulting metadata.



The patient must be registered/active in the selected network and satisfy the account/identity prerequisites. The exact error text can vary by failed check.



#### Fabric upload



The Fabric upload endpoint uses backend SSI authorization and the Fabric Gateway. It does not require the user to switch MetaMask to a Fabric network. A successful response includes Fabric record metadata such as its record ID, transaction ID, and CID.



#### Viewing and downloading



The retrieval sequence checks identity and access, fetches encrypted bytes from IPFS, verifies SHA-256 against the stored ciphertext digest, then decrypts. A successful source-ledger transaction does not imply that cross-chain relay work has completed.



*<!-- TODO: missing screenshot doctor dashboard -->*

*<!-- TODO: missing screenshot doctor record upload form -->*

*<!-- TODO: missing screenshot doctor authorized records -->*

*<!-- TODO: missing screenshot doctor login signature request -->*



### Hospital



Hospital functions are governed by the account’s assigned permissions and the active backend/ledger routes. Do not assume that every hospital-facing page represents a fully integrated workflow.



### Admin



The admin area includes governance and monitoring views. Backend admin routes expose account and operational metadata; this is not intended to expose private medical-file contents. Analytics uploads accept CSV, XLSX, XLS, and JSON; PDF is unsupported.



<p align="center">

  <img src="CareLink-Frontend/public/6.jpeg" alt="Admin dashboard showing platform counts and governance panels" width="900">

</p>

<p align="center"><em>Admin dashboard screenshot. Counts are a point-in-time sample; the image also includes a MetaMask panel and public wallet addresses, so crop or retake it before public release if those details should not be shown.</em></p>



*<!-- TODO: missing screenshot admin analytics Field Mapping results -->*



### Common status messages



| Status/message | Meaning |

|---|---|

| Upload successful | The upload request completed at the current stage; check the returned record status. |

| CID generated | IPFS returned a content identifier for the uploaded ciphertext. |

| Transaction pending | An EVM transaction was submitted but is not yet confirmed. |

| Transaction confirmed | The transaction was verified/confirmed on its source network. |

| Relay pending | Source state is confirmed, but destination synchronization is not complete. |

| Not anchored (`not_anchored`) | Patient storage-only metadata exists without a ledger anchor. |

| FHIR completed / failed | Dataset transformation completed or returned an error. |

| Unauthorized | Authentication, role, SSI, or record-permission checks did not allow the operation. |

| Integrity verification failed | Retrieved ciphertext did not match the stored digest; decryption should not proceed. |



## Experimental Results



The figures below are **prototype-level**, non-concurrent measurements on public EVM testnets and a local workstation. They are not production benchmarks. The EVM values below are recalculated from the successful rows in the checked-in CSV files under `metrics/results/`; failed attempts are excluded from latency averages.



### Native EVM transaction baseline



| Network / result set | Attempts | Successful rows used | Mean confirmation latency | P95 latency | Approx. successful TPS | Gas used |

|---|---:|---:|---:|---:|---:|---:|

| Ethereum Sepolia native baseline | 20 | 20 | 13,553.70 ms | 21,851.60 ms | 0.074 | 21,000 |

| Polygon Amoy native baseline | 20 | 7 | 5,415.14 ms | 6,114.60 ms | 0.185 | 21,000 |



**Interpretation:** Polygon’s successful transactions in this sample confirmed faster than Ethereum’s successful transactions. The Polygon CSV contains 20 attempts but only 7 successful rows; the remaining 13 rows are not included in the successful-subset latency summary. This result does not describe overall success probability.



### CareLink EVM update operation



| Operation / network | Attempts | Successful rows used | Mean confirmation latency | P95 latency | Gas used |

|---|---:|---:|---:|---:|---:|

| `updateBloodGroup` / Ethereum Sepolia | 20 | 10 | 14,116.60 ms | 25,130.25 ms | 39,138 |



The update CSV contains 20 attempts and 10 successful rows; the remaining 10 rows are not included in the successful-subset latency summary. Against the native Ethereum sample, those successful update rows show **+4.15% mean latency**, **+15.00% P95 latency**, and **+18,138 gas (+86.37%)**. These comparisons use small, non-concurrent samples and different successful subsets; they are indicative only and should not be generalized to other network conditions.



### IPFS throughput measurements



The following values were supplied in the project results brief. The corresponding raw IPFS benchmark data is not present in this repository, so these measurements could not be independently recalculated here.



| File size | Upload (ms) | Download (ms) | Upload (MiB/s) | Download (MiB/s) |

|---:|---:|---:|---:|---:|

| 100 KB | 16.629 | 6.527 | 2.020 | 19.055 |

| 1 MB | 54.859 | 7.741 | 19.669 | 137.119 |

| 5 MB | 66.679 | 29.948 | 76.294 | 194.295 |

| 10 MB | 93.901 | 38.283 | 108.984 | 275.923 |

| 25 MB | 149.635 | 80.275 | 169.196 | 314.366 |

| 50 MB | 271.463 | 172.543 | 186.423 | 300.172 |



The results brief reports SHA-256 verification passing for all six tested sizes, mean upload time of 108.862 ms (median 80.29 ms), mean download time of 55.886 ms (median 34.116 ms), peak upload throughput of 186.423 MiB/s, and peak download throughput of 314.366 MiB/s.



### Cross-chain and analytics results



| Area | Reported observation | Evidence note |

|---|---|---|

| Cross-ledger relay | Six directional vectors executed; audit confirmation delay 2,094 ms. | Supplied project result; detailed raw timing data is not committed here. |

| Fabric | Channel remained stable over an observed 50-block height. | Supplied project result; a reproducible Fabric benchmark log is not committed here. |

| Dataset analytics | 100% quality score on compliant synthetic inputs; invalid rows quarantined. | Pipeline behavior is implemented; screenshot `8.jpeg` shows one 10,000-row sample. |

| Automated Python tests | 288 tests reported as passing. | Could not be reproduced in this environment because `pytest` is not installed. |

| Synthetic data | Four synthetic hospital datasets reported. | Repository contains dataset directories for four hospital labels; generated/sample contents are not clinical data. |



**Disclaimer:** These results support prototype-level feasibility only. They do not establish production readiness, clinical validity, service-level objectives, safe performance under concurrent load, or suitability for clinical use. Benchmarking should be repeated with published scripts, raw datasets, environment details, and explicit treatment of failed transactions.



## Security Model and Trust Boundaries



### What the implementation provides



- Encrypted file payloads are uploaded to IPFS; records store metadata and integrity references rather than plaintext file bytes.

- SHA-256 is checked over downloaded ciphertext before decryption.

- AES-256-GCM provides authenticated encryption in the backend record service.

- The backend applies authentication, role checks, SSI-related checks, and record authorization on the routes that require them.

- EVM contracts and Fabric chaincode maintain their respective state and audit operations.

- The relay is implemented as a trusted backend service and stores audit state in the application persistence layer.



### What it does not claim



- IPFS does not enforce access control or confidentiality. Those depend on encryption, keys, authorization, and operational controls.

- The design is not a trustless bridge and does not provide atomic cross-chain transactions.

- It does not establish HIPAA/GDPR compliance, clinical validity, or formal verification.

- Blockchain integrity does not prove that submitted medical information is accurate or appropriate.

- The current deployment/testing is not evidence of production availability or safe scaling.



### Operational hygiene



- Keep `.env`, wallet files, certificates, private keys, and test credentials out of commits.

- Protect and back up the record-key wrapping secret. MongoDB stores encrypted key material; losing or changing the wrapping secret can make existing keys unusable.

- Use synthetic data only. Do not put personal health information on a public testnet or into public IPFS infrastructure.

- Restrict IPFS API, MongoDB, Fabric identity files, RPC credentials, and admin endpoints to trusted local/deployment networks.

- Rotate exposed credentials and test accounts; never paste secret values into issues, screenshots, logs, or the README.



## Troubleshooting



| Symptom | Checks and action |

|---|---|

| Frontend cannot reach backend | Verify Vite is on 4173 and the manual-workflow backend is on 5002. Leave `VITE_API_BASE_URL` unset to use the Vite proxy, or set it to `http://localhost:5002/api`; do not use the frontend example’s port-5000 value with this workflow. |

| Frontend opens on 4174 | Stop the conflicting process and free port 4173; do not change the documented app port to 4174. |

| Backend analytics request fails | Confirm analytics is healthy on port 8000 and start backend with `ANALYTICS_BASE_URL=http://127.0.0.1:8000`. |

| Backend cannot connect to MongoDB | Confirm `carelink-mongo` is running and `MONGODB_URI` points to the host-appropriate MongoDB address. |

| Record encryption fails during setup | Configure `MEDICAL_RECORD_KEY_ENCRYPTION_SECRET` with at least 32 characters; keep it private and stable for existing stored keys. |

| EVM transaction cannot be prepared/submitted | Check MetaMask’s selected chain, test funds, RPC configuration, deployed contract addresses, and that the patient is active on the selected network. |

| Fabric peer reports Docker socket mount error | Use the peer-only recovery commands in [Fabric peer recovery](#fabric-peer-recovery); preserve volumes and verify channel access afterwards. |

| Fabric TLS connection fails | Keep `FABRIC_PEER_ENDPOINT=127.0.0.1:7051` and `FABRIC_PEER_HOST_ALIAS=peer0.carelink.com`; check local certificate paths and that the peer is listening. |

| Fabric channel/chaincode query fails | Confirm orderer and peer containers are running and `FABRIC_CHANNEL` is `carelinkchannel` with the configured chaincode. Do not rerun initialization as a routine fix. |

| Retrieved file fails integrity verification | Do not decrypt or serve the file. Check the CID, stored ciphertext hash, and IPFS response; treat a mismatch as a failed retrieval. |

| Analytics rejects an upload | Use CSV, XLSX, XLS, or JSON; ensure the uploaded file is non-empty and valid for the selected pipeline. PDF is unsupported. |

| Root npm workspace command fails | Use explicit package paths such as `npm --prefix backend ...` and `npm --prefix CareLink-Frontend ...`; the root workspace list references a missing `frontend/` path. |



## Limitations



- The system is a research prototype, not a production or clinical platform.

- EVM transaction costs and synchronization overhead have not been evaluated at scale or under concurrent load.

- The available analytics examples use synthetic data; no real hospital dataset has been validated.

- The relay is backend-dependent and asynchronous. While relay audit state is persisted, robust restart/reorganization handling and production fault-recovery guarantees remain to be established.

- Encryption-key wrapping depends on an application-managed secret; this is not a KMS or HSM deployment.

- Ethereum and Polygon testing uses testnets; Fabric is a local network.

- Some frontend areas are static, incomplete, or not fully connected to backend workflows.

- Screenshots are point-in-time examples, may display test account metadata, and do not demonstrate that every workflow is currently healthy.

- No clinical workflow validation, institutional review, security certification, privacy compliance assessment, or production disaster-recovery exercise is claimed.



## Future Work



- Evaluate Solidity gas cost and optimize state updates without weakening authorization.

- Repeat benchmarks under controlled, concurrent workloads and publish raw data and execution scripts.

- Test with appropriately governed, de-identified datasets and involve clinical/domain reviewers.

- Improve relay checkpointing, recovery, idempotency, and handling of chain reorganizations and outages.

- Integrate KMS/HSM-backed key management and a reviewed key-rotation/recovery process.

- Explore zero-knowledge proofs and formal verification as future research; they are not implemented claims of this prototype.

- Expand FHIR mappings and validation rules with interoperability test cases.

- Evaluate ML-based analytics only with suitable governance, validation, and bias assessment.

- Complete frontend integration and accessibility/usability review for each role.



## SDG Alignment



| UN Sustainable Development Goal | Project connection |

|---|---|

| **SDG 3 — Good Health and Well-Being** | Researches controlled access to interoperable health information; it does not establish clinical benefit. |

| **SDG 9 — Industry, Innovation and Infrastructure** | Demonstrates an experimental integration across distributed ledger and data infrastructure. |

| **SDG 16 — Peace, Justice and Strong Institutions** | Explores traceable permission and audit mechanisms; it does not replace institutional governance. |



## Documentation



The repository currently has a documentation area, but it contains placeholders rather than the requested project PDFs.



- [Documentation area README](docs/README.md)

- `docs/` does not currently contain a Blackbook PDF.

- `docs/` does not currently contain a Research Paper PDF.

- `docs/` does not currently contain a User Manual PDF.



*<!-- TODO: add the Blackbook PDF under docs/ and link it here -->*

*<!-- TODO: add the Research Paper PDF under docs/ and link it here -->*

*<!-- TODO: add the User Manual PDF under docs/ and link it here -->*



## Project Team



- **Project:** CareLink Ledger — A Decentralized Trust Infrastructure for Interoperable Healthcare Data Ecosystems

- **Programme:** B.Tech Final Year Project, A.Y. 2026–2027

- **Department:** Computer Engineering

- **Institute:** K. K. Wagh Institute of Engineering Education and Research (KKWIEER), Hirabai Haridas Vidyanagari, Amrutdham, Panchavati, Nashik – 422003

- **Affiliation:** Autonomous Institute, affiliated to Savitribai Phule Pune University



| Student | Roll / PRN |

|---|---|

| Palak M. Lokwani | B231301072 |

| Nakshatra G. Rao | B231301116 |

| Dhruvesh K. Patil | B231301100 |

| Vaishnavi D. Dhiwar | B231301028 |



- **Internal Guide:** Prof. J. R. Mankar

- **Head of Department:** Prof. Dr. S. M. Kamalapur



## Citation



```bibtex

@misc{carelink-ledger-2026,

  title        = {CareLink Ledger: A Decentralized Trust Infrastructure for

                  Interoperable Healthcare Data Ecosystems},

  author       = {Lokwani, Palak M. and Rao, Nakshatra G. and

                  Patil, Dhruvesh K. and Dhiwar, Vaishnavi D.},

  howpublished = {B.Tech Final Year Project, Department of Computer Engineering,

                  K. K. Wagh Institute of Engineering Education and Research},

  year         = {2026},

  note         = {Academic research prototype, A.Y. 2026--2027}

}

```



## License



The repository contains a `LICENSE` file, but it is empty (0 bytes). No license is currently stated, so usage and redistribution terms are unclear.



*<!-- TODO: confirm licensing with the project guide, then add the approved license text. MIT is only a suggestion after that confirmation. -->*



**---**



<p align="center">

  CareLink Ledger · Academic research prototype · Not for clinical use

</p>
