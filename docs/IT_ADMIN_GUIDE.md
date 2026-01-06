# LLM-in-a-Box: IT Administrator Guide

**Technical Guide for IT Support Staff and System Administrators**

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Deployment Options](#deployment-options)
3. [Configuration](#configuration)
4. [Security](#security)
5. [Monitoring and Maintenance](#monitoring-and-maintenance)
6. [Troubleshooting](#troubleshooting)
7. [Advanced Configuration](#advanced-configuration)

## Architecture Overview

### System Components

LLM-in-a-Box consists of six core services orchestrated via Docker Compose:

#### 1. Traefik (Reverse Proxy)
- **Image**: `traefik:v3.5`
- **Port**: 80 (HTTP), 443 (HTTPS - optional)
- **Role**: Routes incoming requests to appropriate services
- **Configuration**: File-based routing rules in `services/proxy/rules/`
- **Networks**: `proxy_net` (connects to all services)

#### 2. LiteLLM (Model Router)
- **Image**: `litellm/litellm:v1.79.1-stable`
- **Port**: 4000 (internal)
- **Role**: Universal API router providing OpenAI-compatible interface
- **Configuration**: `services/llm-router/litellm_config.yml`
- **Database**: PostgreSQL (`routerdb`)
- **Networks**: `model_router_net`, `llm_net`, `proxy_net`

#### 3. OpenWebUI (Chat Interface)
- **Image**: `ghcr.io/open-webui/open-webui:v0.6.36`
- **Port**: 8080 (internal)
- **Role**: Web-based chat interface for end users
- **Database**: PostgreSQL (`chatuidb`)
- **Networks**: `proxy_net`, `llm_net`, `chatui_net`

#### 4. Ollama (Model Server)
- **Image**: `ollama/ollama:0.12.11`
- **Port**: 11434 (internal)
- **Role**: Self-hosted model server for open-source models
- **Profiles**: `ollama-cpu`, `ollama-gpu`
- **Networks**: `model_router_net`

#### 5. Docling (Document Extraction)
- **Image**: `quay.io/docling-project/docling-serve-cpu:v1.1.0` (CPU) or `docling-serve-cu124:v1.1.0` (GPU)
- **Port**: 5001 (internal)
- **Role**: Advanced document extraction for RAG workflows
- **Profiles**: `docling-cpu`, `docling-gpu`
- **Networks**: `chatui_net`

#### 6. PostgreSQL (State Storage)
- **Image**: `postgres:18.1-alpine3.22`
- **Port**: 5432 (internal)
- **Instances**: 
  - `routerdb` - LiteLLM state
  - `chatuidb` - OpenWebUI state
- **Networks**: `model_router_net`, `chatui_net`

#### 7. Qdrant (Vector Database - Optional)
- **Image**: `qdrant/qdrant:v1.15.5`
- **Port**: 6333 (internal)
- **Role**: Vector storage for RAG embeddings
- **Profile**: `vectordb-cpu`
- **Networks**: `chatui_net`

### Network Architecture

```
proxy_net (Traefik, OpenWebUI, LiteLLM)
    |
model_router_net (LiteLLM, Ollama, routerdb)
    |
llm_net (LiteLLM, OpenWebUI)
    |
chatui_net (OpenWebUI, chatuidb, Docling, Qdrant)
```

### Data Flow

1. **User Request** → Traefik (port 80)
2. **Traefik** → Routes to OpenWebUI (chat interface) or LiteLLM (API)
3. **OpenWebUI** → Sends API requests to LiteLLM
4. **LiteLLM** → Routes to:
   - Commercial APIs (OpenAI, Anthropic, Google)
   - Local Ollama instance
   - Other configured model providers
5. **Response** → Flows back through the chain

## Deployment Options

### Option 1: Docker Compose (Recommended for Initial Deployment)

**Best For**: Single-server deployments, development, small to medium research groups

**Prerequisites**:
- Docker Desktop or compatible container runtime
- Pixi package manager
- 16GB+ RAM, 50GB+ storage

**Deployment Steps**:

1. **Clone and Initialize Template**:
```bash
git clone https://github.com/complexity-science-hub/llm-in-a-box-template.git
cd llm-in-a-box-template
pixi run tpl-init-cruft
cd <generated-project-name>
```

2. **Generate Environment Configuration**:
```bash
./generate-env.sh
# Edit .env file with your specific values
```

3. **Configure Secrets**:
```bash
# Generate secure passwords
openssl rand -hex 32  # For each secret in .env

# Or use SOPS/Age for encrypted secrets (see Security section)
```

4. **Start Services**:
```bash
# CPU-only deployment
docker compose \
  --profile llminabox \
  --profile ollama-cpu \
  --profile docling-cpu \
  --profile vectordb-cpu \
  up -d

# GPU-enabled deployment
docker compose \
  --profile llminabox \
  --profile ollama-gpu \
  --profile docling-gpu \
  --profile vectordb-cpu \
  up -d
```

5. **Verify Deployment**:
```bash
docker compose ps  # Check all services are running
docker compose logs -f  # Monitor logs
```

### Option 2: Kubernetes with FluxCD (Production Scale)

**Best For**: Multi-server deployments, high availability, production environments

**Prerequisites**:
- Kubernetes cluster (k3s or other)
- FluxCD installed
- SSL certificate management (Let's Encrypt or similar)

**Deployment**: See [Advanced Kubernetes Setup](setup-advanced-k3s-fluxcd.md)

**Key Advantages**:
- High availability
- Automatic scaling
- GitOps workflow
- SSL certificate automation

## Configuration

### Environment Variables

Key environment variables in `.env`:

#### Domain Configuration
```bash
ROOT_DOMAIN=llminabox.yourdomain.edu
TZ=America/New_York
```

#### Database Configuration
```bash
# LiteLLM Router Database
LLM_ROUTER_DB=llm_router_db
LLM_ROUTER_DB_USER=llm_router_db_user
LLM_ROUTER_DB_PASSWORD=<secure-password>

# OpenWebUI Database
CHAT_UI_DB=chat_ui_db
CHAT_UI_DB_USER=chat_ui_db_user
CHAT_UI_DB_PASSWORD=<secure-password>
```

#### LiteLLM Configuration
```bash
LITELLM_MASTER_KEY=<secure-key>
LITELLM_SALT_KEY=<secure-key>
LITELLM_UI_USERNAME=admin
LITELLM_UI_PASSWORD=<secure-password>
```

#### API Keys (for commercial models)
```bash
ROUTER_OPENAI_API_KEY=sk-...
ROUTER_ANTHROPIC_API_KEY=sk-ant-...
```

#### OpenWebUI Configuration
```bash
CHAT_UI_SECRET_KEY=<secure-key>
```

#### Vector Database
```bash
QDRANT__SERVICE__API_KEY=<secure-key>
```

### LiteLLM Model Configuration

Edit `services/llm-router/litellm_config.yml` to configure models:

```yaml
model_list:
  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o-2024-11-20
      api_key: os.environ/OPENAI_API_KEY
  
  - model_name: gemma2:2b
    litellm_params:
      model: ollama_chat/gemma2:2b
      api_base: http://ollama:11434
```

### Traefik Configuration

Routing rules in `services/proxy/rules/`:

- `middlewares.yml`: Authentication and security middleware
- `middlewares-chains.yml`: Middleware chains
- `tls-opts.yml`: TLS configuration (for HTTPS)

### Service Profiles

Docker Compose profiles control which services start:

- `llminabox`: Core services (Traefik, LiteLLM, OpenWebUI, databases)
- `ollama-cpu`: CPU-only Ollama
- `ollama-gpu`: GPU-enabled Ollama
- `docling-cpu`: CPU-only Docling
- `docling-gpu`: GPU-enabled Docling
- `vectordb-cpu`: Qdrant vector database
- `auth`: Keycloak SSO (currently disabled)

## Security

### Secret Management

#### Option 1: Environment Variables (Simple)

Store secrets in `.env` file (not in version control):
```bash
# .env (add to .gitignore)
LITELLM_MASTER_KEY=your-secret-here
```

#### Option 2: SOPS/Age (Recommended for Production)

Encrypt secrets with SOPS and Age:

1. **Generate Age Key**:
```bash
age-keygen -o key.txt
```

2. **Add Public Key**:
Add public key to `public-age-keys.txt`

3. **Encrypt Secrets**:
```bash
pixi run secrets-encrypt
```

4. **Decrypt for Use**:
```bash
pixi run secrets-decrypt
```

5. **Configure Files to Encrypt**:
Edit `scripts/secops_config.sh`:
```bash
FILES_TO_ENCRYPT=".env services/llm-router/google_vertexai.json"
```

### Network Security

- **Internal Networks**: Services communicate via Docker networks (not exposed externally)
- **Traefik Exposure**: Only Traefik is exposed on port 80/443
- **Service Discovery**: Services use Docker DNS for internal communication

### Authentication

#### Basic Authentication (Current)

- LiteLLM UI: Username/password from environment variables
- OpenWebUI: User accounts managed in OpenWebUI interface

#### SSO Integration (Advanced)

**Keycloak** (commented out in docker-compose.yml):
- Uncomment Keycloak service
- Configure realm and clients
- Update Traefik middleware to use Keycloak

**CILogon** (for educational institutions):
- See [CILogon Integration Guide](cilogon-integration.md)
- Configure OIDC in OpenWebUI environment variables

### SSL/TLS Configuration

For production, enable HTTPS:

1. **Configure Traefik TLS**:
   - Uncomment TLS configuration in docker-compose.yml
   - Set up Let's Encrypt or use existing certificates
   - Configure Cloudflare (if using) for DNS challenge

2. **Update Environment**:
```bash
# In docker-compose.yml, uncomment:
# - --entrypoints.websecure.address=:443
# - --certificatesResolvers.dns-cloudflare.acme...
```

### Access Control

- **API Keys**: Manage in LiteLLM UI (`http://llm.domain/ui`)
- **Rate Limiting**: Configure in LiteLLM settings
- **Budget Controls**: Set per-API-key budgets in LiteLLM
- **Model Restrictions**: Limit which models each API key can access

## Monitoring and Maintenance

### Health Checks

All services include health checks:
```bash
docker compose ps  # Shows health status
```

### Logging

**View Logs**:
```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f llmrouter
docker compose logs -f chatui
```

**Log Locations**:
- Traefik: `proxy_logs` volume
- Application logs: Container stdout/stderr

### Monitoring

**Resource Usage**:
```bash
docker stats
```

**Database Monitoring**:
```bash
# Connect to databases
docker exec -it routerdb psql -U llm_router_db_user -d llm_router_db
docker exec -it chatuidb psql -U chat_ui_db_user -d chat_ui_db
```

### Backup Procedures

**Database Backups**:
```bash
# Backup LiteLLM database
docker exec routerdb pg_dump -U llm_router_db_user llm_router_db > backup_router_$(date +%Y%m%d).sql

# Backup OpenWebUI database
docker exec chatuidb pg_dump -U chat_ui_db_user chat_ui_db > backup_chatui_$(date +%Y%m%d).sql
```

**Volume Backups**:
```bash
# Backup model storage
docker run --rm -v ollama:/data -v $(pwd):/backup alpine tar czf /backup/ollama_backup_$(date +%Y%m%d).tar.gz /data
```

### Updates

**Update Container Images**:
```bash
docker compose pull
docker compose up -d
```

**Update Template** (if using Cruft):
```bash
cruft update
```

### Maintenance Windows

**Recommended Schedule**:
- **Weekly**: Check logs for errors
- **Monthly**: Update container images
- **Quarterly**: Review and rotate secrets
- **As Needed**: Update models in Ollama

## Troubleshooting

### Services Not Starting

**Check Service Status**:
```bash
docker compose ps
docker compose logs <service-name>
```

**Common Issues**:
- **Port Conflicts**: Check if port 80 is available
- **Database Not Ready**: Wait for health checks, check database logs
- **Network Issues**: Verify Docker networks are created
- **Resource Constraints**: Check available RAM/disk space

### Database Connection Errors

**Symptoms**: Services fail to connect to databases

**Solutions**:
1. Wait for database health checks to pass
2. Verify database credentials in `.env`
3. Check database logs: `docker compose logs routerdb chatuidb`
4. Verify network connectivity: `docker network inspect proxy_net`

### Model Router Issues

**Models Not Appearing**:
1. Check `litellm_config.yml` syntax
2. Verify API keys are set in environment
3. Check LiteLLM logs: `docker compose logs llmrouter`
4. Restart router: `docker compose restart llmrouter`

**API Errors**:
1. Verify API key is valid
2. Check model name matches exactly (case-sensitive)
3. Review LiteLLM UI for error messages
4. Check rate limits and budgets

### Performance Issues

**Slow Responses**:
- **Local Models**: Use GPU if available, or smaller models
- **Commercial APIs**: Check network latency, API status
- **System Resources**: Monitor CPU/RAM usage with `docker stats`

**High Resource Usage**:
- Limit concurrent requests
- Use smaller models for routine tasks
- Consider scaling horizontally (Kubernetes)

### Network Issues

**Services Can't Communicate**:
1. Verify Docker networks: `docker network ls`
2. Check service network assignments in docker-compose.yml
3. Test connectivity: `docker exec llmrouter ping ollama`

**External Access Issues**:
1. Verify Traefik is running: `docker compose logs proxy`
2. Check hosts file configuration (for local development)
3. Verify DNS resolution for production domains
4. Check firewall rules

## Advanced Configuration

### Custom Model Servers

Add custom model servers in `litellm_config.yml`:
```yaml
- model_name: custom-model
  litellm_params:
    model: openai/custom-model
    api_base: http://custom-server:8000
    api_key: os.environ/CUSTOM_API_KEY
```

### Load Balancing

For high-traffic deployments:
- Deploy multiple LiteLLM instances
- Use Traefik load balancing
- Configure session affinity if needed

### High Availability

**Database Replication**:
- Set up PostgreSQL replication
- Use managed database services (RDS, Cloud SQL)

**Service Redundancy**:
- Deploy multiple instances behind load balancer
- Use Kubernetes for automatic failover

### Custom Integrations

**Webhooks**: Configure in LiteLLM for event notifications

**Monitoring Integration**:
- Prometheus metrics (if enabled)
- Grafana dashboards
- Custom alerting rules

### Resource Limits

Set resource limits in docker-compose.yml:
```yaml
services:
  llmrouter:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G
```

## Additional Resources

- [Quick Start Guide](QUICKSTART.md) - Initial setup instructions
- [Executive Summary](EXECUTIVE_SUMMARY.md) - Strategic overview
- [Public Understanding](PUBLIC_UNDERSTANDING.md) - User-facing documentation
- [Researcher Guide](RESEARCHER_GUIDE.md) - End-user guide
- [Quick Reference](QUICK_REFERENCE.md) - Common commands and configurations
- [Architecture Diagrams](diagrams/) - Visual system documentation
- [Glossary](GLOSSARY.md) - Technical term definitions
- [CILogon Integration](cilogon-integration.md) - SSO setup for educational institutions
- [Kubernetes Deployment](setup-advanced-k3s-fluxcd.md) - Advanced deployment guide

## Support and Community

- **GitHub Issues**: Report bugs and request features
- **Documentation**: Check all docs in `docs/` directory
- **Community**: Engage with other users and contributors

