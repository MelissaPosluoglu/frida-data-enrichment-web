# FRIDA – Intelligent Data Enrichment

Interactive web demonstration of FRIDA, an AI-driven data
enrichment platform for automated information extraction,
medical device regulatory monitoring, and web scraping workflows.

**[Explore the interactive web demonstration](https://melissaposluoglu.github.io/frida-data-enrichment-web/)**

## Project Background

FRIDA (Fraunhofer Intelligente Datenanreicherung) was originally
developed in 2025 as a collaborative university project.

The project explores how artificial intelligence, automated web
scraping, and structured data extraction can support information
retrieval and regulatory monitoring across different domains,
with a particular focus on medical device regulation.

In 2026, FRIDA was adapted for portfolio presentation, including
an English-language interface, improved navigation, security
hardening, and a dedicated interactive web demonstration.

| | |
| --- | --- |
| Original development | 2025 |
| Portfolio adaptation | 2026 |
| Project type | Collaborative university project |
| Primary domains | Medical informatics, AI-assisted data enrichment |
| Deployment | GitHub Pages |

## Core Use Cases

### Medical Device Regulatory Monitoring

FRIDA supports the retrieval and organization of regulatory
information, including FDA Warning Letters and medical device
labeling requirements.

The MedTech interface provides structured website management,
filtering, and comparison of previously collected information.

### Automated Web Scraping

The application provides a configurable workflow for defining
scraping tasks, including target URLs, execution intervals,
project labels, and output formats.

The original backend supports scheduled scraping and the
management of collected results.

### AI-Assisted Information Retrieval

The original application combines natural-language interaction
with AI-assisted information retrieval and specialized workflows.

Users can interact with the platform through a conversational
interface and explore different data enrichment use cases.

### Website Change Detection

FRIDA supports the comparison of previously collected website
content, allowing users to identify and review changes between
different versions.

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Zustand
- React Query

### Original Backend

- Python
- FastAPI
- SQLModel
- PostgreSQL
- S3-compatible object storage
- Ollama
- LangChain and LangGraph
- Playwright and Beautiful Soup
- Docker Compose

## Portfolio Web Edition

This repository contains a compiled, browser-based demonstration
of the original FRIDA interface.

The public edition deliberately operates independently from the
original backend and uses synthetic example data and scripted
responses to demonstrate the application's workflows.

| Functionality | Original application | Public web edition |
| --- | --- | --- |
| Conversational interface | AI-powered | Simulated responses |
| Web scraping | Backend execution | Simulated workflow |
| Job scheduling | Backend scheduler | Local demonstration |
| MedTech monitoring | Database-backed | Synthetic examples |
| Website comparison | Scraped content | Example snapshots |
| Authentication | Backend authentication | Demo access |
| Data persistence | Database | Temporary browser memory |

The public edition does not perform live scraping, send requests
to an AI provider, or connect to a production database.

All example results are illustrative and must not be used as
actual regulatory, clinical, or commercial information.

## Security and Privacy

The public demonstration is intentionally separated from the
fully functional local application.

The portfolio edition includes:

- No exposed backend services
- No API credentials in the deployed frontend
- No real user authentication or production accounts
- No live AI or web scraping requests
- Synthetic demonstration data
- Temporary, non-persistent demo state
- Removal of student identification numbers and personal
  email addresses from the public interface

The original local application has also undergone authentication
hardening, dependency reviews, secret scanning, and integration
smoke testing as part of the portfolio preparation.

These measures support a controlled demonstration environment
without presenting it as a production-ready public service.

## Portfolio Adaptation

The 2026 adaptation focused on:

- Local development environment configuration
- English-language interface improvements
- Navigation and usability improvements
- Authentication and API access hardening
- Credential and personal data removal
- Dependency security review
- Integration smoke testing
- Separation of functional and demonstration environments
- Static web deployment through GitHub Pages

## Source Repository

This repository contains the generated frontend demonstration
assets rather than the complete application source code.

The original application, backend implementation, and local
development environment are maintained separately in a private
repository.

## Acknowledgements

FRIDA was developed collaboratively in 2025.

The original project contributors are credited within the
application. This web edition preserves the original visual
identity and presents an adapted version of the project for
portfolio and demonstration purposes.

## Usage and Licensing

This repository is provided for portfolio viewing and
demonstration purposes.

No open-source license is granted. Rights to the original
project, branding, and assets remain with their respective
rights holders.

