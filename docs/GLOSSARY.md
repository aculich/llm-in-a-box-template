# LLM-in-a-Box Glossary

Definitions of technical terms and concepts used in LLM-in-a-Box documentation.

## A

**API (Application Programming Interface)**
A set of protocols and tools for building software applications. LLM-in-a-Box provides an OpenAI-compatible API for programmatic access to AI models.

**API Key**
A unique identifier used to authenticate API requests. In LLM-in-a-Box, API keys are managed through the LiteLLM UI and control access to models.

**Anthropic**
A company that develops AI models including Claude. LLM-in-a-Box can route requests to Anthropic's API.

## B

**Budget**
A spending limit set on API keys in LiteLLM to control costs. When the budget is exceeded, requests are rejected.

## C

**CILogon**
A federated identity service for research and education. LLM-in-a-Box supports CILogon for institutional authentication.

**Container**
A lightweight, isolated environment for running applications. LLM-in-a-Box uses Docker containers for all services.

**Cruft**
A tool for managing project templates. LLM-in-a-Box uses Cruft to enable easy updates and customization.

## D

**Docker**
A platform for containerizing applications. LLM-in-a-Box is deployed using Docker Compose.

**Docker Compose**
A tool for defining and running multi-container Docker applications. LLM-in-a-Box uses Docker Compose to orchestrate all services.

**Docling**
A document extraction service that processes PDFs, Word documents, and other formats for RAG workflows. Part of the LLM-in-a-Box stack.

## E

**Embedding**
A numerical representation of text that captures semantic meaning. Used in RAG systems to find similar documents.

**Environment Variables**
Configuration values stored in the `.env` file that control how services behave.

## F

**FERPA (Family Educational Rights and Privacy Act)**
U.S. federal law protecting student educational records. LLM-in-a-Box helps comply with FERPA by keeping data on-premise.

## G

**GDPR (General Data Protection Regulation)**
EU data protection law. LLM-in-a-Box supports GDPR compliance through data sovereignty and control.

**GPU (Graphics Processing Unit)**
Specialized hardware that accelerates AI model inference. LLM-in-a-Box supports GPU-enabled deployments for faster local models.

## H

**HIPAA (Health Insurance Portability and Accountability Act)**
U.S. federal law protecting health information. LLM-in-a-Box enables HIPAA-compliant AI workflows by keeping data on-premise.

## K

**Keycloak**
An open-source identity and access management solution. LLM-in-a-Box includes Keycloak support for SSO (currently optional).

## L

**LiteLLM**
A universal model router that provides a single API interface to multiple AI providers. Core component of LLM-in-a-Box.

**LLM (Large Language Model)**
An AI model trained on vast amounts of text data to understand and generate human-like text. Examples include GPT-4, Claude, and Llama.

**Local Model**
An AI model running on your own infrastructure (via Ollama) rather than through a commercial API.

## M

**Model Router**
A service (LiteLLM) that routes requests to appropriate AI models, whether commercial APIs or local instances.

## O

**Ollama**
A tool for running large language models locally. LLM-in-a-Box uses Ollama to serve open-source models on your infrastructure.

**OpenWebUI**
An open-source web interface for interacting with LLM models. Provides the chat interface in LLM-in-a-Box.

## P

**PostgreSQL**
An open-source relational database. LLM-in-a-Box uses PostgreSQL to store state for LiteLLM and OpenWebUI.

**Profile (Docker Compose)**
A way to selectively start services in Docker Compose. LLM-in-a-Box uses profiles like `ollama-cpu` and `ollama-gpu` to control which services run.

**Pixi**
A package manager used to manage dependencies and tooling for LLM-in-a-Box setup.

## Q

**Qdrant**
A vector database used for storing embeddings in RAG systems. Optional component of LLM-in-a-Box.

## R

**RAG (Retrieval-Augmented Generation)**
A technique that enhances LLM responses by retrieving relevant information from a knowledge base (like uploaded documents) before generating an answer.

**Rate Limiting**
Controlling how many requests can be made in a given time period. LiteLLM supports rate limiting per API key.

**Reproducibility**
The ability to reproduce research results. LLM-in-a-Box supports reproducibility by allowing consistent use of specific model versions.

**Reverse Proxy**
A server (Traefik in LLM-in-a-Box) that sits between clients and services, routing requests and handling SSL/TLS.

**RSE (Research Software Engineer)**
A professional who develops and maintains software for research. LLM-in-a-Box packages RSE expertise into a reusable template.

## S

**Self-Hosting**
Running software on your own infrastructure rather than using cloud services. LLM-in-a-Box enables self-hosting of AI models.

**SOPS (Secrets OPerationS)**
A tool for encrypting files containing secrets. LLM-in-a-Box uses SOPS with Age for secure secret management.

**SSO (Single Sign-On)**
Authentication system that allows users to log in once and access multiple services. LLM-in-a-Box supports SSO via Keycloak or CILogon.

**Sovereignty (Data Sovereignty)**
The concept that data should be subject to the laws and governance of the country where it's stored. LLM-in-a-Box supports data sovereignty by keeping data on-premise.

## T

**Traefik**
A reverse proxy and load balancer. LLM-in-a-Box uses Traefik to route requests to appropriate services.

## V

**Vector Database**
A database optimized for storing and searching high-dimensional vectors (embeddings). Qdrant is the vector database in LLM-in-a-Box.

**Volume (Docker)**
Persistent storage for Docker containers. LLM-in-a-Box uses volumes to store models, databases, and other persistent data.

## Related Resources

- [Quick Reference](QUICK_REFERENCE.md) - Common commands and configurations
- [Public Understanding](PUBLIC_UNDERSTANDING.md) - Accessible explanations
- [Executive Summary](EXECUTIVE_SUMMARY.md) - Strategic overview
- [Researcher Guide](RESEARCHER_GUIDE.md) - Practical usage guide
- [IT Admin Guide](IT_ADMIN_GUIDE.md) - Technical documentation
- [Architecture Diagrams](diagrams/) - Visual documentation

