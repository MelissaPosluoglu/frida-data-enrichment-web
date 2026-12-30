<div align="center">
  <img src="images/logo.jpg" alt="FRIDA – Fraunhofer Intelligente Datenanreicherung" width="270">

  <h1>FRIDA</h1>
  <h3>Intelligent Data Enrichment &amp; Regulatory Monitoring</h3>

  <p>AI-assisted information retrieval, automated web data extraction and medical device regulatory monitoring in one unified platform.</p>

  <p><strong><a href="https://melissaposluoglu.github.io/frida-data-enrichment-web/">Explore the interactive live demo</a></strong></p>

  <p><strong>2025 · University of Stuttgart · Client project for Fraunhofer</strong></p>
  <p>Study Project (Studienprojekt) · Portfolio web edition (2026)</p>
</div>

---

## Project background

**FRIDA (Fraunhofer Intelligente Datenanreicherung)** was developed in 2025 by a student team at the University of Stuttgart as part of the Study Project module (*Studienprojekt*), with a Fraunhofer institute serving as our external project client.

The project investigated how artificial intelligence, automated web scraping and structured data extraction could support information retrieval and regulatory monitoring. A particular focus was the medical technology domain, where relevant information is distributed across multiple sources and changes over time.

The team developed a full-stack application that brings conversational information retrieval, configurable data collection and website change detection together in a single interface.

In 2026, FRIDA was adapted for portfolio presentation with an English-language interface, usability improvements, security hardening of the original application and a publicly accessible, interactive web demonstration.

| | |
| --- | --- |
| Original development | 2025 |
| Academic context | Study Project (*Studienprojekt*), University of Stuttgart |
| External project client | Fraunhofer |
| Project type | Collaborative full-stack university project |
| Focus areas | AI-assisted data enrichment, medical informatics and web automation |
| Portfolio adaptation | 2026 |
| Public deployment | GitHub Pages |

## Core capabilities

| Capability | Purpose |
| --- | --- |
| **AI-assisted information retrieval** | Explore information through a conversational interface and specialized retrieval workflows. |
| **Automated web scraping** | Configure target websites, execution intervals, project labels and output formats for structured data collection. |
| **Medical device regulatory monitoring** | Organize and explore information related to FDA warning letters and medical device labeling requirements. |
| **Website change detection** | Compare collected website content across versions to identify and review changes. |
| **Scraping job management** | Configure and manage collection tasks and their results in a structured workflow. |

## Technology stack

The original application combines a modern web interface with a Python-based backend, AI-assisted retrieval and automated web data collection.

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| State and data management | Zustand, React Query |
| Backend and API | Python, FastAPI, SQLModel |
| Data persistence | PostgreSQL, S3-compatible object storage |
| AI and orchestration | Ollama, LangChain, LangGraph |
| Web scraping | Playwright, Beautiful Soup |
| Local infrastructure | Docker Compose |
| Portfolio deployment | GitHub Pages |

### Original system architecture

The following conceptual overview illustrates the responsibilities of the original full-stack application. The public web demonstration does not connect to these backend services.

```mermaid
flowchart TD
    UI["React / TypeScript frontend"] --> API["FastAPI backend"]
    API --> AI["AI-assisted retrieval"]
    API --> WS["Web scraping and job management"]
    API --> DB["PostgreSQL and SQLModel"]
    API --> STORAGE["S3-compatible object storage"]
    AI --> LLM["Ollama · LangChain · LangGraph"]
    WS --> TOOLS["Playwright · Beautiful Soup"]
```

## Interactive portfolio web edition

**[Launch FRIDA in your browser](https://melissaposluoglu.github.io/frida-data-enrichment-web/)**

The public demonstration showcases the interface and key interaction flows without requiring a local installation, account, API key or running backend. It uses synthetic example data and simulated responses.

### Explore the demo

1. Open the demonstration to view the FRIDA landing page.
2. Select **Log in to demo** to start a simulated visitor session and go directly to the chat interface. No account, password or registration is required.
3. Try the conversational interface and the available example workflows. Use **Home** to return to the landing page or **Reset demo** to start over with a fresh session.

At the bottom of the landing page, the **Our team** section introduces the University of Stuttgart student team and the Fraunhofer project team. Select either team to view its members. The Fraunhofer logo and the accompanying link open the official [Fraunhofer Stuttgart website](https://www.stuttgart.fraunhofer.de/) in a new tab.

| Functionality | Original full-stack application | Public web demonstration |
| --- | --- | --- |
| Conversational interface | AI-assisted retrieval | Scripted responses |
| Web scraping | Backend-based data collection | Simulated workflows |
| Scraping jobs | Backend-managed tasks | Local interaction simulation |
| MedTech monitoring | Stored regulatory information | Synthetic examples |
| Website comparison | Collected website versions | Illustrative snapshots |
| Authentication | Backend authentication | One-click simulated visitor session |
| Data persistence | Database and object storage | Temporary browser state |

The demonstration is intended to illustrate the application's functionality and user experience. It does not perform live scraping, send requests to an AI provider or connect to a production database. Regulatory examples are illustrative, not authoritative regulatory, clinical or commercial information.

## Security and privacy

The public web edition deliberately separates the portfolio interface from the original application infrastructure.

- No exposed backend services or API credentials.
- No production accounts or real authentication in the demonstration; the login button starts an in-memory demo session only.
- No live AI-provider requests or scraping operations.
- Synthetic example data and temporary demo state.
- External navigation is disabled except for the fixed, official Fraunhofer Stuttgart link on the landing page.
- Student identifiers and personal email addresses removed from the portfolio edition.

The original local application also underwent authentication and API hardening, dependency reviews, secret scanning and integration smoke testing during portfolio preparation. These steps do not constitute a certification of production readiness.

## Portfolio adaptation

The 2026 update focused on making the original project accessible and presentable while preserving its visual identity and core workflows:

- English-language interface and improved navigation.
- Refined usability and local development configuration.
- Security and privacy review of the original application.
- Clear separation of functional backend services and public demo behavior.
- Static deployment of the interactive portfolio edition through GitHub Pages.

## Repository scope

This repository contains the compiled frontend of the **FRIDA portfolio web edition**. The original full-stack source code, backend services and local development environment are maintained separately in a private repository.

## Acknowledgements

FRIDA originated as a collaborative Study Project at the University of Stuttgart in 2025. We developed the project for our external client from Fraunhofer as part of the academic module. The original project team is credited in the application, and the original visual identity has been retained.

## Usage and licensing

Provided for portfolio viewing and demonstration. No open-source license is granted in this repository. Rights to the original project, branding and third-party assets remain with their respective rights holders.
