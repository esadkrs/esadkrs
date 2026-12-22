<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:101C30,100:54DCEF&text=Esad%20Kiris&fontColor=FFFFFF&fontSize=58&fontAlignY=36&desc=Ideas%20made%20real.&descAlignY=58&descSize=20" alt="Esad Kiris — Ideas made real." width="100%" />

### AI-Enabled Product Engineering · Mobile · Cloud

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=54DCEF&center=true&vCenter=true&width=620&lines=Private+%26+offline+AI+that+never+phones+home;AI+agents+with+a+human+in+the+loop;React+Native+%2B+Expo+apps+in+production;Node.js+%2B+PostgreSQL+backends+on+AWS;Floor+plans+in%2C+3D+homes+out" alt="Typing SVG" />

[![Website](https://img.shields.io/badge/kirisconsulting.tech-101C30?style=for-the-badge&logo=googlechrome&logoColor=54DCEF)](https://kirisconsulting.tech)
[![Projects](https://img.shields.io/badge/Projects-54DCEF?style=for-the-badge&logo=rocket&logoColor=101C30)](https://kirisconsulting.tech/projects)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mehmet-esad-kiris)
[![Email](https://img.shields.io/badge/Email-101C30?style=for-the-badge&logo=maildotru&logoColor=54DCEF)](mailto:esad@kirisconsulting.tech)

</div>

## 👋 Hi, I'm Esad

I'm **Mehmet Esad Kiris**, founder of **[Kiris Consulting](https://kirisconsulting.tech)**. I build AI-enabled products end to end: the model, the mobile app in your hand, the API behind it, and the infrastructure it runs on.

- 🧠 **Private & offline AI** — assistants that run on a phone or inside your network, for teams that can't send data to a cloud model
- 🤖 **AI agents with guardrails** — every agent I ship validates its own output and asks a person before it acts
- 📱 **React Native & Expo** — production apps with maps, barcode scanning, push notifications and OTA updates
- ☁️ **Node.js, PostgreSQL & AWS** — APIs, event-driven pipelines and query tuning (one endpoint went **61× faster**)
- 🇨🇦 Based in Ontario, working with clients across **Canada, the USA and remotely**

---

## 🗺️ What I build

```mermaid
flowchart LR
    U(["People<br/>staff, field crews, customers"])

    subgraph EXP["Experience"]
        direction TB
        M["Mobile apps<br/>React Native · Expo · SwiftUI"]
        W["Web apps<br/>React · Next.js · Three.js"]
    end

    subgraph CORE["Backend"]
        direction TB
        API["APIs<br/>Node.js · Express · FeathersJS"]
        BUS{{"Events<br/>NATS · WebSocket"}}
        DB[("PostgreSQL")]
    end

    subgraph AI["AI layer"]
        direction TB
        AG["Agents<br/>plan, validate, ask"]
        LOC["Local inference<br/>MLX · Core ML"]
        DOC["Document AI<br/>Textract · Rekognition"]
    end

    subgraph OPS["Infrastructure"]
        direction TB
        AWS["AWS<br/>EC2 · RDS · S3 · Lambda"]
        CD["Delivery<br/>Docker · Ansible · PM2 · Actions"]
    end

    U --> M
    U --> W
    M --> API
    W --> API
    API --> DB
    API --> BUS
    BUS --> AG
    BUS --> DOC
    AG --> LOC
    DB -.-> AWS
    DOC -.-> AWS
    CD -.-> AWS

    classDef navy fill:#101C30,stroke:#54DCEF,stroke-width:1.5px,color:#FFFFFF;
    classDef cyan fill:#54DCEF,stroke:#101C30,stroke-width:1.5px,color:#101C30;
    class M,W,API,DB,AWS,CD,DOC navy;
    class U,BUS,AG,LOC cyan;
```

---

## 🚀 Featured projects

Full write-ups with animated walkthroughs live at **[kirisconsulting.tech/projects](https://kirisconsulting.tech/projects)**.

### 🧠 AI

| Project | What it does | Built with |
| --- | --- | --- |
| **[Voice Minutes](https://kirisconsulting.tech/projects/voice-minutes)** | iPhone app that records a meeting, tells speakers apart and writes the minutes on the device. No account, no server. | Swift · SwiftUI · SwiftData · Core ML · MLX |
| **[Private Document Assistant](https://kirisconsulting.tech/projects/private-document-assistant)** | Local document Q&A for medical and legal teams. Inference, embeddings and storage stay inside the organization. | Local inference · Local embeddings · PostgreSQL · Docker |
| **[On-Premises Knowledge Assistant](https://kirisconsulting.tech/projects/on-premises-knowledge-assistant)** | Search across authorized internal documents on infrastructure the organization controls, with outbound services disabled. | Local inference · Local embeddings · PostgreSQL · Docker |
| **[Internal Operations Agent](https://kirisconsulting.tech/projects/internal-operations-agent)** | Coordinates internal tasks through approved tools and waits for human approval before any external action. | OpenClaw / Hermes Agent · Node.js · PostgreSQL |
| **[Document Intake & Review Agent](https://kirisconsulting.tech/projects/document-intake-review-agent)** | Organizes incoming documents, drafts the extracted fields and routes uncertain results to a reviewer. | Node.js · Local inference · PostgreSQL |
| **[Floor Plan to 3D Home](https://kirisconsulting.tech/projects/floor-plan-to-3d-home)** | Turns a 2D floor plan into an editable 3D home for a home builder's design studio. | Next.js · React Three Fiber · TypeScript · Claude Agent SDK |
| **[Home Design Studio](https://kirisconsulting.tech/projects/home-design-studio)** | Self-hosted 3D studio where staff swap finishes, cabinets and upgrades, with options priced as they go. | Next.js · React · React Three Fiber · SQLite |
| **[Catalog-Based Home Design Agent](https://kirisconsulting.tech/projects/catalog-home-design-agent)** | Designs a home inside and out in one style using only the studio's own catalog; every result is checked before saving. | Claude Agent SDK · TypeScript · Zod · SQLite |
| **[AI Research Workspace](https://kirisconsulting.tech/projects/ai-research-workspace)** | Search approved sources, draft summaries with references, review before sharing. | React · TypeScript · Node.js · PostgreSQL |
| **[Mobile AI Field Assistant](https://kirisconsulting.tech/projects/mobile-ai-field-assistant)** | Turns field notes into structured draft reports with deliberate sync and human review. | React Native · TypeScript · Node.js · PostgreSQL |
| **[ML Model Deployment API](https://kirisconsulting.tech/projects/ml-model-deployment-api)** | Deploys and manages ML models behind Node.js APIs with scaling, monitoring and A/B testing. | Node.js · Express · TensorFlow · Redis · Kubernetes |

### 📱 Mobile

| Project | What it does | Built with |
| --- | --- | --- |
| **[Enterprise Fleet Management](https://kirisconsulting.tech/projects/enterprise-fleet-management)** | Real-time fleet tracking with route optimization, geofencing and predictive maintenance. | React Native · TypeScript · Maps · WebSocket · Firebase |
| **[Document Digitization Suite](https://kirisconsulting.tech/projects/document-digitization-suite)** | Scanning app with OCR, automated data extraction, digital signatures and secure document management. | React Native · AWS Rekognition · Expo Camera · S3 |
| **[Secure Enterprise Messenger](https://kirisconsulting.tech/projects/secure-enterprise-messenger)** | End-to-end encrypted team messaging with compliance controls, audit trails and secure file sharing. | React Native · TypeScript · WebSocket · Expo Notifications |

### ☁️ Cloud

| Project | What it does | Built with |
| --- | --- | --- |
| **[Zero Trust Authentication](https://kirisconsulting.tech/projects/zero-trust-authentication)** | Identity management with risk-based authentication and continuous authorization monitoring. | Node.js · Express · Cognito · OAuth2 · JWT · Redis |
| **[Real-time Data Pipeline](https://kirisconsulting.tech/projects/real-time-data-pipeline)** | High-throughput analytics and ETL pipeline with fault tolerance and data-quality monitoring. | Node.js · PostgreSQL · Redis · RabbitMQ · Socket.IO |
| **[Document Intelligence System](https://kirisconsulting.tech/projects/document-intelligence-system)** | Automated document classification and data extraction with compliance monitoring. | AWS Textract · Lambda · S3 · ElasticSearch · PostgreSQL |
| **[3D Asset Library Pipeline](https://kirisconsulting.tech/projects/3d-asset-library-pipeline)** | Imports 3D model packs into a catalog: one scale, one orientation, browser-ready compression, thumbnail, license. | Node.js · TypeScript · glTF Transform · SQLite |
| **[Cloud Resource Manager](https://kirisconsulting.tech/projects/cloud-resource-manager)** | Multi-cloud infrastructure management with cost optimization, compliance checks and disaster recovery. | AWS SDK · Terraform · Kubernetes · Prometheus · Grafana |

---

## 🔬 Under the hood

### Agents that ask first

Every agent I build follows the same contract: it can plan and draft on its own, but it validates its work and stops for a person before anything leaves the building.

```mermaid
sequenceDiagram
    autonumber
    actor P as Person
    participant A as Agent
    participant V as Validator
    participant T as Approved tools

    P->>A: Request
    A->>A: Plan the steps
    loop Until checks pass
        A->>V: Draft result
        V-->>A: Pass or fail with reasons
    end
    alt Checks keep failing
        A-->>P: Escalate with what went wrong
    else Checks pass
        A->>P: Ask for approval
        P-->>A: Approved
        A->>T: Execute
        T-->>P: Done, with an audit trail
    end
```

### Private AI: the meeting never leaves the phone

Voice Minutes runs the whole pipeline on Apple silicon. There is no backend to breach because there is no backend.

```mermaid
flowchart LR
    subgraph PHONE["On the iPhone"]
        direction LR
        R(["Record"]) --> T["Transcribe"] --> I["Identify<br/>speakers"] --> S["Summarize<br/>minutes + action items"] --> ST[("SwiftData")]
    end
    ST --> SH(["Share<br/>when you choose"])
    PHONE -. "no account · no server" .-x C(("Cloud"))

    classDef navy fill:#101C30,stroke:#54DCEF,stroke-width:1.5px,color:#FFFFFF;
    classDef cyan fill:#54DCEF,stroke:#101C30,stroke-width:1.5px,color:#101C30;
    classDef off fill:#FFFFFF,stroke:#9AA4B2,stroke-dasharray:4 4,color:#9AA4B2;
    class T,I,S,ST navy;
    class R,SH cyan;
    class C off;
```

### Floor plan in, 3D home out

A model reads the plan, staff confirm the reading, and only the reviewed plan becomes geometry. The same catalog feeds the design agent and the pricing.

```mermaid
flowchart LR
    FP(["2D floor plan"]) --> RD["Model reads<br/>walls, rooms, openings"]
    RD --> RV{"Staff<br/>review"}
    RV -- "fix" --> RD
    RV -- "approve" --> B["Build editable<br/>3D home"]

    PK(["3D model packs"]) --> N["Normalize scale<br/>and orientation"] --> O["Compress<br/>+ thumbnail"] --> CAT[("Catalog<br/>source + license")]

    CAT --> DA["Design agent<br/>catalog items only"]
    B --> DA
    DA --> CK{"Checks"}
    CK -- "fail" --> DA
    CK -- "pass" --> STU["Design studio<br/>customize + price"]

    classDef navy fill:#101C30,stroke:#54DCEF,stroke-width:1.5px,color:#FFFFFF;
    classDef cyan fill:#54DCEF,stroke:#101C30,stroke-width:1.5px,color:#101C30;
    class RD,B,N,O,CAT,DA navy;
    class FP,PK,STU,RV,CK cyan;
```

---

## 📈 Receipts

| Result | How |
| --- | --- |
| ⚡ **61× faster** listing endpoint | CTE-first refactor after `EXPLAIN ANALYZE`, result parity checked before merge |
| ⚡ **11× faster** lot query | Rewrite of the SQL only, application logic untouched |
| 🗄️ **CentOS → Ubuntu 24.04** production migration | PostgreSQL upgraded to 18, PM2-managed services, NATS reconnect logic, database mirroring |
| 📱 **Expo Go → development builds**, then SDK 54 → 55 | EAS Build, OTA updates, React Navigation v6 → v7, Apple Maps on iOS |
| 🔎 **OCR text search across 8+ screens** | Photo text made searchable throughout a field operations app |

---

## 🛠️ Toolbox

```mermaid
mindmap
  root((Esad))
    AI
      Claude Agent SDK
      MLX
      Core ML
      Local embeddings
      Textract and Rekognition
    Mobile
      React Native
      Expo and EAS
      Swift and SwiftUI
      SwiftData
    Web
      React
      Next.js
      React Three Fiber
      Tailwind CSS
    Backend
      Node.js
      Express
      FeathersJS
      PostgreSQL
      NATS
      Redis
    Cloud
      AWS
      Docker
      Ansible
      PM2
      GitHub Actions
```

<div align="center">

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Swift](https://img.shields.io/badge/-Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/-React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/-Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/-Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![FeathersJS](https://img.shields.io/badge/-FeathersJS-333333?style=flat-square&logo=feathers&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![NATS](https://img.shields.io/badge/-NATS-27AAE1?style=flat-square&logo=natsdotio&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/-Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![PM2](https://img.shields.io/badge/-PM2-2B037A?style=flat-square&logo=pm2&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Jest](https://img.shields.io/badge/-Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Mocha](https://img.shields.io/badge/-Mocha-8D6748?style=flat-square&logo=mocha&logoColor=white)

</div>

---

## 🧪 In the lab

- 📸 **On-device vision for iOS** — itemizing batches of photos with Apple's Vision and Foundation Models frameworks, fully offline
- 🏙️ **What's On Kingston** — an events and city guide for Kingston, Ontario, for visitors and locals
- 🎮 **Browser games in Three.js** — because every engineer needs a side quest

<details>
<summary>📂 Earlier work</summary>

<br/>

- **GenieCRUD Platform** — PostgreSQL + Node.js + Retool CRUD platform for property and supplier management
- **VaultCheckins** — event-driven monitoring app using NATS, PM2 and FeathersJS
- **OCR Pipeline** — document scanning with AWS Rekognition and Textract
- **CWV Mobile Client** — React Native + Expo app powering field operations
- **Docstore Automation** — PostgreSQL + Node pipelines for large-scale drawing and document processing
- **Server-Setup-Automation** — Ansible playbooks for automated Ubuntu server provisioning
- **Kingston Stuff** — local recreation data app with mapping and dashboards
- **Kiris Consulting site** — Vite + React + Tailwind, hosted on S3 behind CloudFront

</details>

---

## 📊 GitHub activity

<div align="center">

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=esadkrs&bg_color=101C30&color=54DCEF&line=54DCEF&point=FFFFFF&area=true&area_color=54DCEF&hide_border=true)

![Profile Summary](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=esadkrs&theme=github_dark)

</div>

---

<div align="center">

## 🤝 Let's build what's next

Have something in mind? I reply within 24 hours.

[![Start a conversation](https://img.shields.io/badge/Start_a_conversation-54DCEF?style=for-the-badge&logo=imessage&logoColor=101C30)](https://kirisconsulting.tech/contact#chat)
[![Digital card](https://img.shields.io/badge/Digital_card-101C30?style=for-the-badge&logo=contactlesspayment&logoColor=54DCEF)](https://kirisconsulting.tech/card)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mehmet-esad-kiris)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/kirisconsulting/)

<sub>👨‍👩‍👧‍👦 Family-driven builder who values maintainability and clean architecture.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:54DCEF,100:101C30&section=footer" alt="" width="100%" />

</div>
