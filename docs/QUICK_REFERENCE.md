# LLM-in-a-Box: Quick Reference

Quick lookup guide for common commands, configurations, and troubleshooting.

## Quick Start Commands

### Initial Setup
```bash
# Clone and initialize
git clone https://github.com/complexity-science-hub/llm-in-a-box-template.git
cd llm-in-a-box-template
pixi run tpl-init-cruft
cd <generated-project-name>

# Generate environment file
./generate-env.sh

# Start services (CPU)
docker compose --profile llminabox --profile ollama-cpu --profile docling-cpu --profile vectordb-cpu up -d

# Start services (GPU)
docker compose --profile llminabox --profile ollama-gpu --profile docling-gpu --profile vectordb-cpu up -d
```

### Service Management
```bash
# Check service status
docker compose ps

# View logs
docker compose logs -f
docker compose logs -f <service-name>

# Restart a service
docker compose restart <service-name>

# Stop all services
docker compose down

# Stop and remove all data
docker compose down -v
```

## Service URLs

### Local Development (project.docker)
- **Chat Interface**: http://chat.project.docker
- **Model Router UI**: http://llm.project.docker/ui
- **Model Router API**: http://llm.project.docker/v1

### Production (your domain)
- **Chat Interface**: http://chat.yourdomain.edu
- **Model Router UI**: http://llm.yourdomain.edu/ui
- **Model Router API**: http://llm.yourdomain.edu/v1

## Common Configurations

### Environment Variables (.env)
```bash
# Domain
ROOT_DOMAIN=llminabox.yourdomain.edu
TZ=America/New_York

# Database (generate with: openssl rand -hex 32)
LLM_ROUTER_DB=llm_router_db
LLM_ROUTER_DB_USER=llm_router_db_user
LLM_ROUTER_DB_PASSWORD=<secure-password>

CHAT_UI_DB=chat_ui_db
CHAT_UI_DB_USER=chat_ui_db_user
CHAT_UI_DB_PASSWORD=<secure-password>

# LiteLLM
LITELLM_MASTER_KEY=<secure-key>
LITELLM_SALT_KEY=<secure-key>
LITELLM_UI_USERNAME=admin
LITELLM_UI_PASSWORD=<secure-password>

# API Keys
ROUTER_OPENAI_API_KEY=sk-...
ROUTER_ANTHROPIC_API_KEY=sk-ant-...

# OpenWebUI
CHAT_UI_SECRET_KEY=<secure-key>

# Qdrant
QDRANT__SERVICE__API_KEY=<secure-key>
```

### Model Configuration

Edit `services/llm-router/litellm_config.yml`:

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

## Ollama Model Management

```bash
# Connect to Ollama container
docker exec -it ollama /bin/bash

# Pull a model
ollama pull gemma2:2b
ollama pull llama3.2:3b

# List models
ollama list

# Run a model directly
ollama run gemma2:2b "Hello, how are you?"

# Remove a model
ollama rm gemma2:2b
```

## API Usage

### Python Example
```python
from openai import OpenAI

client = OpenAI(
    base_url="http://llmrouter:4000/v1",
    api_key="your-api-key"
)

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Your question"}]
)
print(response.choices[0].message.content)
```

### cURL Example
```bash
curl -X POST http://llmrouter:4000/v1/chat/completions \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

## Troubleshooting

### Services Not Starting
```bash
# Check status
docker compose ps

# Check logs
docker compose logs <service-name>

# Common services: llmrouter, chatui, routerdb, chatuidb, proxy
```

### Can't Access URLs
```bash
# Check if port 80 is available
lsof -i :80  # macOS/Linux
netstat -ano | findstr :80  # Windows

# Check Traefik logs
docker compose logs proxy

# Verify hosts file (local development)
cat /etc/hosts  # Should include project.docker entries
```

### Models Not Showing
```bash
# Check API keys in .env
grep API_KEY .env

# Restart router after adding models
docker compose restart llmrouter

# Check LiteLLM config
cat services/llm-router/litellm_config.yml
```

### Database Issues
```bash
# Check database logs
docker compose logs routerdb chatuidb

# Connect to database
docker exec -it routerdb psql -U llm_router_db_user -d llm_router_db
docker exec -it chatuidb psql -U chat_ui_db_user -d chat_ui_db
```

### Performance Issues
```bash
# Check resource usage
docker stats

# Check specific service
docker stats <container-name>

# View detailed logs
docker compose logs -f <service-name>
```

## Secret Management

### Generate Secure Secrets
```bash
# Generate random hex string
openssl rand -hex 32

# Use for: passwords, API keys, secret keys
```

### Encrypt Secrets (SOPS/Age)
```bash
# Encrypt
pixi run secrets-encrypt

# Decrypt
pixi run secrets-decrypt

# Add new key
age-keygen -o key.txt
# Add public key to public-age-keys.txt
```

## Backup and Restore

### Database Backups
```bash
# Backup LiteLLM database
docker exec routerdb pg_dump -U llm_router_db_user llm_router_db > backup_router_$(date +%Y%m%d).sql

# Backup OpenWebUI database
docker exec chatuidb pg_dump -U chat_ui_db_user chat_ui_db > backup_chatui_$(date +%Y%m%d).sql
```

### Volume Backups
```bash
# Backup Ollama models
docker run --rm -v ollama:/data -v $(pwd):/backup alpine tar czf /backup/ollama_backup_$(date +%Y%m%d).tar.gz /data
```

## Updates

### Update Container Images
```bash
docker compose pull
docker compose up -d
```

### Update Template (Cruft)
```bash
cruft update
```

## Docker Compose Profiles

| Profile | Services Included |
|---------|------------------|
| `llminabox` | Core services (Traefik, LiteLLM, OpenWebUI, databases) |
| `ollama-cpu` | CPU-only Ollama |
| `ollama-gpu` | GPU-enabled Ollama |
| `docling-cpu` | CPU-only Docling |
| `docling-gpu` | GPU-enabled Docling |
| `vectordb-cpu` | Qdrant vector database |

## Common Service Names

| Container Name | Service | Purpose |
|---------------|---------|---------|
| `proxy` | Traefik | Reverse proxy |
| `llmrouter` | LiteLLM | Model router |
| `chatui` | OpenWebUI | Chat interface |
| `ollama` | Ollama | Local model server |
| `docling` | Docling | Document extraction |
| `qdrant` | Qdrant | Vector database |
| `routerdb` | PostgreSQL | LiteLLM state |
| `chatuidb` | PostgreSQL | OpenWebUI state |

## Network Names

- `proxy_net`: Traefik and exposed services
- `model_router_net`: LiteLLM, Ollama, router database
- `llm_net`: LiteLLM and OpenWebUI communication
- `chatui_net`: OpenWebUI, databases, Docling, Qdrant

## Health Checks

```bash
# Check all services
docker compose ps

# Check specific service health
docker inspect <container-name> | grep Health -A 10

# Manual health check
curl http://llmrouter:4000/health/liveliness
curl http://docling:5001/health
```

## Useful Commands

```bash
# View resource usage
docker stats

# Execute command in container
docker exec -it <container-name> /bin/bash

# View network configuration
docker network inspect proxy_net

# Clean up unused resources
docker system prune -a

# View volume usage
docker volume ls
docker volume inspect <volume-name>
```

## Related Documentation

- [Quick Start Guide](QUICKSTART.md) - Detailed setup instructions
- [Public Understanding](PUBLIC_UNDERSTANDING.md) - Overview for general audiences
- [Executive Summary](EXECUTIVE_SUMMARY.md) - Strategic overview
- [Researcher Guide](RESEARCHER_GUIDE.md) - User guide
- [IT Admin Guide](IT_ADMIN_GUIDE.md) - Technical details
- [Glossary](GLOSSARY.md) - Term definitions
- [Architecture Diagrams](diagrams/) - Visual documentation

