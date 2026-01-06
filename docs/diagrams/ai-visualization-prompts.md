# AI Visualization Prompts for LLM-in-a-Box

This document provides prompt templates for generating AI visualizations from the Mermaid diagrams, similar to the approach used in [rrid-proposal-story](https://github.com/rrid-ucb/rrid-proposal-story).

## Prompt Generation Strategy

Each Mermaid diagram can be converted into descriptive prompts for AI image generation. The prompts should:
1. Describe the system architecture visually
2. Include relationships and data flows
3. Be suitable for both technical and public audiences
4. Maintain visual consistency across diagrams

## Diagram Prompts

### 1. Architecture Overview

#### Technical Audience Prompt
```
Create a technical architecture diagram showing LLM-in-a-Box system components:
- Traefik reverse proxy at the entry point receiving requests from users and API clients
- OpenWebUI chat interface and LiteLLM model router as core services
- Ollama for local models and external commercial APIs (OpenAI, Anthropic, Google) for cloud models
- Docling document extraction service and Qdrant vector database for RAG capabilities
- PostgreSQL databases for state storage
- Show network connections and data flows between components
- Use a clean, technical diagram style with labeled boxes and arrows
- Color code: Proxy (blue), Chat UI (purple), Router (orange), Models (green/red), Data services (teal/yellow)
```

#### Public Audience Prompt
```
Create an accessible diagram explaining how LLM-in-a-Box works:
- Show a user at the top sending requests
- A central routing system that connects to different AI models
- Both local AI models (running on your own computers) and cloud-based AI services
- Document processing system that can read and understand uploaded files
- Storage systems that remember conversations and documents
- Use friendly, approachable visual style with clear labels
- Show the flow of information from user request to AI response
- Make it clear that data stays on your infrastructure
```

### 2. Deployment Flow

#### Technical Audience Prompt
```
Create a deployment flowchart showing the step-by-step process:
- Start with repository cloning and template initialization
- Configuration steps: environment setup, secret management
- Service startup sequence: Traefik → Databases → Router → Chat UI
- Optional services: Ollama, Docling, Qdrant
- Health checks and verification steps
- Model configuration and API key setup
- Use flowchart style with decision diamonds and process boxes
- Show error handling paths and troubleshooting loops
- Technical, precise style suitable for system administrators
```

#### Public Audience Prompt
```
Create a friendly step-by-step guide showing how to set up LLM-in-a-Box:
- Show the journey from "getting started" to "ready to use"
- Break down into simple steps: download, configure, start
- Show what happens behind the scenes when services start
- Include verification steps to ensure everything works
- Use a welcoming, educational style
- Make it feel achievable and not overwhelming
- Show the end result: researchers using the system
```

### 3. Data Flow

#### Technical Audience Prompt
```
Create a sequence diagram showing data flow through LLM-in-a-Box:
- User request flows through Traefik proxy to OpenWebUI
- OpenWebUI queries LiteLLM router with API key
- Router validates and routes to appropriate model (Ollama or commercial API)
- Response flows back through the chain
- Show document upload and processing flow through Docling
- Vector storage in Qdrant for RAG capabilities
- Database interactions for state management
- Use technical sequence diagram style with clear actor boxes
- Show timing and asynchronous operations
```

#### Public Audience Prompt
```
Create a visual story showing how a question becomes an answer:
- Start with a researcher asking a question
- Show the question traveling through the system
- Illustrate how the system finds the right AI model to answer
- Show the answer coming back to the researcher
- Include a second story: uploading a document and asking questions about it
- Show how the system "reads" the document and uses it to answer
- Use a friendly, narrative style
- Make the technical process feel accessible
```

### 4. Model Routing

#### Technical Audience Prompt
```
Create a decision flow diagram showing how LiteLLM routes requests:
- Incoming API request with model name and API key
- Authentication and authorization checks
- Budget and rate limit validation
- Model lookup and routing decision
- Three paths: OpenAI API, Anthropic API, Google API, or local Ollama
- Response formatting and usage logging
- Show error paths for invalid requests
- Use technical flowchart style with clear decision points
- Color code different model providers
```

#### Public Audience Prompt
```
Create a diagram showing how LLM-in-a-Box chooses which AI to use:
- Show a question coming in
- Illustrate the system "thinking" about which AI model is best
- Show different AI options: commercial services and local models
- Explain how the system picks the right one
- Show the answer coming back
- Use friendly, approachable style
- Make it clear that users don't need to choose - the system does it
- Show cost considerations in an accessible way
```

### 5. RAG Workflow

#### Technical Audience Prompt
```
Create a detailed workflow diagram for Retrieval-Augmented Generation:
- Document upload and extraction via Docling
- Text chunking and embedding generation
- Vector storage in Qdrant
- Query processing: embedding generation and similarity search
- Context retrieval and prompt augmentation
- LLM response generation with source citations
- Show the complete pipeline from document to answer
- Use technical diagram style with clear process boxes
- Highlight the RAG-specific components
```

#### Public Audience Prompt
```
Create a visual explanation of how the system "learns" from documents:
- Show a researcher uploading papers or documents
- Illustrate the system "reading" and understanding the documents
- Show how it stores what it learned
- When the researcher asks a question, show how it finds relevant information
- Show the system combining its knowledge with the documents
- Generate an answer that cites the source documents
- Use a friendly, educational style
- Make the RAG concept accessible to non-technical audiences
```

#### Public Understanding Prompt
```
Create an engaging diagram showing how researchers can build their own AI assistant:
- Show uploading research papers, documentation, or datasets
- The system processes and "memorizes" this information
- When asked questions, it draws from this specific knowledge
- Show examples: literature review, code documentation, institutional knowledge
- Use warm, inviting colors and friendly illustrations
- Show diverse researchers using the system
- Emphasize the "personal AI assistant" concept
```

### 6. Security Architecture

#### Technical Audience Prompt
```
Create a security architecture diagram:
- Secret management: SOPS/Age encryption workflow
- Access control: SSO integration, API keys, rate limiting
- Network security: Traefik proxy, Docker network isolation
- Data protection: on-premise storage, encrypted volumes, audit logging
- Compliance: HIPAA, GDPR, FERPA considerations
- Show security layers and defense in depth
- Use technical security diagram style
- Color code different security domains
```

#### Public Audience Prompt
```
Create a reassuring diagram about data privacy and security:
- Show that data stays on your institution's computers
- Illustrate encryption and access controls
- Show compliance with regulations (healthcare, education, EU data protection)
- Use friendly but professional style
- Make security feel like protection, not barriers
- Show researchers can work with sensitive data safely
- Emphasize privacy and control
```

## Style Guidelines

### For Technical Audiences
- Clean, precise diagrams
- Technical terminology
- Clear component labels
- Standard diagram conventions
- Color coding for component types
- Detailed relationships and flows

### For Public Audiences
- Friendly, approachable style
- Simple language
- Visual metaphors
- Human-centered (show people using the system)
- Educational tone
- Emphasize benefits and outcomes

### Consistency Elements
- Consistent color scheme across diagrams
- Similar component representations
- Unified visual language
- Clear hierarchy and flow
- Professional but accessible

## Generation Workflow

1. **Base Mermaid Diagram**: Start with the technical Mermaid diagram
2. **Extract Components**: Identify all components and relationships
3. **Create Prompt**: Write descriptive prompt based on audience
4. **Generate Image**: Use AI image generation (e.g., Gemini, DALL-E, Midjourney)
5. **Refine**: Iterate on prompt based on results
6. **Document**: Save prompt and resulting image

## Tools and Models

Recommended for image generation:
- **Gemini 3 Pro Image** (as used in rrid-proposal-story)
- **DALL-E 3** (for detailed technical diagrams)
- **Midjourney** (for artistic/public-facing versions)
- **Stable Diffusion** (for open-source alternative)

## Example Variations

For each diagram, consider creating:
1. **Technical version**: Detailed, precise, for IT staff
2. **Public version**: Accessible, friendly, for general audiences
3. **Narrative version**: Story-driven, for presentations
4. **Simplified version**: Minimal, for quick understanding

## Integration with Documentation

These visualizations should complement:
- Narrative explanations in PUBLIC_UNDERSTANDING.md
- Technical details in IT_ADMIN_GUIDE.md
- Use cases in RESEARCHER_GUIDE.md
- Strategic overview in EXECUTIVE_SUMMARY.md

