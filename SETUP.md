# Flight Price Monitor - Setup Guide

## Prerequisites

- Docker and Docker Compose installed
- Google Gemini API key (free from https://ai.google.dev/)
- WhatsApp Business API credentials (or test with alternative notification method)

## Quick Start

### 1. Start n8n Instance

```bash
# Create data directory for persistent storage
mkdir -p data n8n-data

# Start n8n container
docker-compose up -d

# Check container status
docker-compose ps

# View logs
docker-compose logs -f n8n
```

Access n8n at: http://localhost:5678

**Default credentials**:
- Username: `admin`
- Password: `changeme` (change this in docker-compose.yml for security)

### 2. Configure Credentials in n8n

#### Gemini API Credential

1. In n8n, go to **Settings** → **Credentials** → **Add Credential**
2. Search for "HTTP Request" credential type (or create custom credential)
3. Create credential with name: `geminiApi`
4. Add the following configuration:
   - **Type**: Header Auth
   - **Name**: Custom
   - **Value**: Your Gemini API key from https://ai.google.dev/

**To get Gemini API key**:
- Visit https://ai.google.dev/
- Click "Get API key" or "Get started"
- Create/select a project
- Generate API key
- Copy the key (format: `AIza...`)

#### WhatsApp Business API Credential

1. In n8n, go to **Settings** → **Credentials** → **Add Credential**
2. Search for "WhatsApp" credential type
3. Create credential with name: `whatsappApi`
4. Add your WhatsApp Business API credentials:
   - **Phone Number ID**
   - **Access Token**
   - **Business Account ID**

**Alternative for testing**: Use HTTP Request to a webhook service (e.g., webhook.site) instead of WhatsApp initially.

### 3. Import Workflows

The workflows will be created in the `/workflows` directory as you progress through implementation tasks. To import:

1. In n8n, click **Workflows** → **Import from File**
2. Select the workflow JSON file
3. Repeat for all 4 workflows:
   - `main-orchestrator.json`
   - `data-collector.json`
   - `price-analyzer.json`
   - `notification-delivery.json`

### 4. Verify Setup

Check that the following are correctly configured:

- [ ] Docker container running: `docker-compose ps` shows `Up`
- [ ] n8n accessible at http://localhost:5678
- [ ] Data directory mounted: `ls -la data/` shows directory exists
- [ ] Gemini API credential created in n8n
- [ ] WhatsApp API credential created in n8n (or alternative configured)
- [ ] Credentials stored in n8n credential manager (NOT in workflow files)

### 5. Environment Configuration

The Docker Compose configuration includes:

- **Timezone**: America/Sao_Paulo (Brazil timezone for schedule alignment)
- **Data Persistence**: `./data` volume for historical price storage
- **n8n Data**: `./n8n-data` volume for workflow and credential persistence
- **Port**: 5678 (accessible at localhost:5678)

### Directory Structure

```
my-first-spec-project/
├── docker-compose.yml          # Docker configuration
├── SETUP.md                    # This file
├── data/                       # Historical price data (auto-created)
│   └── flight-prices-history.json
├── n8n-data/                   # n8n internal data (auto-created by Docker)
├── workflows/                  # n8n workflow exports
│   ├── main-orchestrator.json
│   ├── data-collector.json
│   ├── price-analyzer.json
│   └── notification-delivery.json
└── .sdd/                       # Specification files
    ├── steering/
    └── specs/flight-price-monitor/
```

## Troubleshooting

### Container won't start

```bash
# Check logs
docker-compose logs n8n

# Rebuild container
docker-compose down
docker-compose up -d --build
```

### Permission issues with data directory

```bash
# Fix permissions
sudo chown -R $USER:$USER data n8n-data
chmod -R 755 data
```

### Cannot access n8n UI

- Verify port 5678 is not in use: `netstat -tuln | grep 5678`
- Check firewall settings
- Try accessing via 127.0.0.1:5678 instead of localhost:5678

### Credentials not working

- Verify credentials are saved in n8n credential manager
- Check credential names match exactly: `geminiApi`, `whatsappApi`
- Test Gemini API key manually: `curl https://generativelanguage.googleapis.com/v1/models?key=YOUR_KEY`

## Security Notes

⚠️ **IMPORTANT**:

1. **Change default password** in docker-compose.yml before deployment
2. **Never commit credentials** to git - they must only be in n8n credential manager
3. **Use .gitignore** for `n8n-data/` and `data/` directories
4. **Restrict access** to n8n UI (use firewall or VPN for production)
5. **Backup credentials** separately from workflow exports

## Next Steps

After setup is complete:

1. Proceed with Task 1.2: Initialize data storage structure
2. Begin implementing workflow files (Tasks 2-5)
3. Test the complete system (Task 6)

## Support

For n8n documentation: https://docs.n8n.io/
For Gemini API docs: https://ai.google.dev/docs
