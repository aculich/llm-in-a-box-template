# LLM-in-a-Box Visualization Index

This index catalogs all diagrams, their Mermaid sources, AI generation prompts, target audiences, and narrative context.

## Diagram Catalog

### 1. Architecture Overview

**Mermaid Source**: `architecture-overview.mmd`

**Purpose**: High-level system architecture showing all components and their relationships

**Target Audiences**:
- Technical: IT administrators, system architects
- Public: Researchers, students, general users

**Narrative Context**: 
- **Technical**: See [IT Admin Guide](../IT_ADMIN_GUIDE.md#architecture-overview)
- **Public**: See [Public Understanding](../PUBLIC_UNDERSTANDING.md#what-is-llm-in-a-box)

**AI Prompts**: See [AI Visualization Prompts](ai-visualization-prompts.md#1-architecture-overview)

**Key Components**:
- Traefik (reverse proxy)
- OpenWebUI (chat interface)
- LiteLLM (model router)
- Ollama (local models)
- Commercial APIs
- Docling (document extraction)
- Qdrant (vector database)
- PostgreSQL (databases)

**Visual Style**:
- Technical: Clean component diagram with network flows
- Public: Friendly system overview with user focus

---

### 2. Deployment Flow

**Mermaid Source**: `deployment-flow.mmd`

**Purpose**: Step-by-step deployment process from initialization to running system

**Target Audiences**:
- Technical: IT administrators, DevOps engineers
- Public: Researchers setting up their own instance

**Narrative Context**:
- **Technical**: See [IT Admin Guide](../IT_ADMIN_GUIDE.md#deployment-options)
- **Public**: See [Quick Start Guide](../QUICKSTART.md)

**AI Prompts**: See [AI Visualization Prompts](ai-visualization-prompts.md#2-deployment-flow)

**Key Steps**:
1. Clone and initialize template
2. Configure environment and secrets
3. Start core services (Traefik, databases)
4. Start application services (router, chat UI)
5. Start optional services (Ollama, Docling, Qdrant)
6. Configure models and API keys
7. Verify deployment

**Visual Style**:
- Technical: Detailed flowchart with decision points
- Public: Friendly step-by-step guide

---

### 3. Data Flow

**Mermaid Source**: `data-flow.mmd`

**Purpose**: Sequence of operations showing how data moves through the system

**Target Audiences**:
- Technical: Developers, system administrators
- Public: Researchers understanding how their requests are processed

**Narrative Context**:
- **Technical**: See [IT Admin Guide](../IT_ADMIN_GUIDE.md#data-flow)
- **Public**: See [Researcher Guide](../RESEARCHER_GUIDE.md#integration-with-research-tools)

**AI Prompts**: See [AI Visualization Prompts](ai-visualization-prompts.md#3-data-flow)

**Key Flows**:
1. Chat interface flow (user → chat UI → router → model → response)
2. Document processing flow (upload → Docling → Qdrant)
3. RAG query flow (question → vector search → context → LLM → answer)

**Visual Style**:
- Technical: Sequence diagram with timing
- Public: Narrative story of question-to-answer journey

---

### 4. Model Routing

**Mermaid Source**: `model-routing.mmd`

**Purpose**: How LiteLLM routes requests to appropriate models

**Target Audiences**:
- Technical: System administrators configuring models
- Public: Researchers understanding model selection

**Narrative Context**:
- **Technical**: See [IT Admin Guide](../IT_ADMIN_GUIDE.md#configuration)
- **Public**: See [Researcher Guide](../RESEARCHER_GUIDE.md#best-practices)

**AI Prompts**: See [AI Visualization Prompts](ai-visualization-prompts.md#4-model-routing)

**Key Decisions**:
- API key validation
- Budget and rate limit checks
- Model lookup and routing
- Commercial vs. local model selection
- Response formatting and logging

**Visual Style**:
- Technical: Decision flowchart
- Public: Friendly explanation of model selection

---

### 5. RAG Workflow

**Mermaid Source**: `rag-workflow.mmd`

**Purpose**: Complete Retrieval-Augmented Generation pipeline

**Target Audiences**:
- Technical: Developers building RAG systems
- Public: Researchers using document-based AI assistants

**Narrative Context**:
- **Technical**: See [IT Admin Guide](../IT_ADMIN_GUIDE.md#advanced-configuration)
- **Public**: See [Researcher Guide](../RESEARCHER_GUIDE.md#use-case-5-custom-research-assistants-rag)

**AI Prompts**: See [AI Visualization Prompts](ai-visualization-prompts.md#5-rag-workflow)

**Key Stages**:
1. Document ingestion (upload → Docling extraction)
2. Processing (chunking → embedding generation)
3. Storage (vector database)
4. Query (embedding → similarity search → context retrieval)
5. Generation (augmented prompt → LLM → cited response)

**Visual Style**:
- Technical: Detailed pipeline diagram
- Public: Story of building a knowledge assistant

---

### 6. Security Architecture

**Mermaid Source**: `security-architecture.mmd`

**Purpose**: Security layers and compliance considerations

**Target Audiences**:
- Technical: Security administrators, compliance officers
- Public: Researchers concerned about data privacy

**Narrative Context**:
- **Technical**: See [IT Admin Guide](../IT_ADMIN_GUIDE.md#security)
- **Public**: See [Public Understanding](../PUBLIC_UNDERSTANDING.md#what-problems-does-it-solve)
- **Executive**: See [Executive Summary](../EXECUTIVE_SUMMARY.md#security-and-compliance)

**AI Prompts**: See [AI Visualization Prompts](ai-visualization-prompts.md#6-security-architecture)

**Key Areas**:
- Secret management (SOPS/Age encryption)
- Access control (SSO, API keys, rate limiting)
- Network security (Traefik, Docker isolation)
- Data protection (on-premise, encryption, audit logs)
- Compliance (HIPAA, GDPR, FERPA)

**Visual Style**:
- Technical: Security architecture diagram
- Public: Reassuring privacy and security overview

---

## Usage Guidelines

### For Documentation

Include diagrams in:
- **Public Understanding**: Architecture overview (public version), RAG workflow (public version)
- **Executive Summary**: Architecture overview, security architecture
- **Researcher Guide**: Data flow, RAG workflow, model routing
- **IT Admin Guide**: All diagrams (technical versions)

### For Presentations

Select diagrams based on audience:
- **Faculty/Leadership**: Architecture overview, security architecture
- **Researchers**: RAG workflow, data flow
- **IT Staff**: All technical diagrams
- **Students**: Public versions of all diagrams

### For Training

Use diagrams in sequence:
1. Architecture overview (what is it?)
2. Deployment flow (how to set it up?)
3. Data flow (how does it work?)
4. Model routing (how are models selected?)
5. RAG workflow (how to use documents?)
6. Security architecture (is it safe?)

## Generation Status

- [ ] Architecture Overview - Technical version
- [ ] Architecture Overview - Public version
- [ ] Deployment Flow - Technical version
- [ ] Deployment Flow - Public version
- [ ] Data Flow - Technical version
- [ ] Data Flow - Public version
- [ ] Model Routing - Technical version
- [ ] Model Routing - Public version
- [ ] RAG Workflow - Technical version
- [ ] RAG Workflow - Public version
- [ ] RAG Workflow - Public Understanding version
- [ ] Security Architecture - Technical version
- [ ] Security Architecture - Public version

## Maintenance

- Update this index when new diagrams are added
- Link to generated images when available
- Maintain consistency across visualizations
- Update prompts based on generation results

## Related Resources

- [Mermaid Diagrams](../diagrams/) - Source files
- [AI Visualization Prompts](ai-visualization-prompts.md) - Prompt templates
- [Main Documentation](../) - Narrative explanations
- [rrid-proposal-story](https://github.com/rrid-ucb/rrid-proposal-story) - Reference implementation

