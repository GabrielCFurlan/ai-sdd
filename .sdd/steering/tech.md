# Technology Stack

## Architecture

**Local AI Agent on n8n**: Automation workflows running locally via Docker, orchestrating scheduled web scraping, price analysis, and WhatsApp notifications.

## Core Technologies

- **Automation Platform**: n8n (self-hosted via Docker)
- **Runtime**: Docker containerized environment
- **Language**: JavaScript/TypeScript (n8n native)
- **AI Integration**: LLM for intelligent data extraction and price analysis
- **Messaging**: WhatsApp API/Integration for notifications

## Key Libraries

- **n8n Nodes**: HTTP Request, Schedule Trigger, Function/Code, WhatsApp Business API
- **Data Processing**: Built-in n8n data transformation capabilities
- **Web Scraping**: HTTP requests with selectors or headless browser integration
- **Storage**: File-based or SQLite for historical price data (lightweight, local)

## Development Standards

### Requirements Format
- **EARS Syntax Mandatory**: All requirements MUST follow Easy Approach to Requirements Syntax with structured template
- **Required Template Structure** for each requirement:
  ```
  #### Main Flow
  WHEN [trigger/preconditions]
  THEN [response/action] SHALL
  WHERE [constraints/conditions]

  #### Alternative Flows
  WHEN [alternative trigger]
  THEN [alternative response]

  #### Error Handling
  IF [error condition]
  THEN [error response] SHALL
  ```
- All requirements must include Main Flow, Alternative Flows, and Error Handling sections
- Use "Flight Price Monitor" (or appropriate system name) as subject in THEN clauses
- WHEN/THEN/WHERE keywords must be in bold formatting (**WHEN**, **THEN**, **WHERE**, **IF**)

### Documentation Quality
- All specs written in Markdown following ai-sdd templates
- Design documents include rationale for technical decisions
- n8n workflow documentation with node configuration details

### Specification Quality
- Requirements before design, design before tasks, tasks before implementation
- Human approval required at each phase transition
- Validation commands used to verify alignment

### AI Collaboration
- Steering files provide project context to AI assistants
- Slash commands (`/sdd:*`) drive the workflow
- Claude Code as the primary AI development environment

### n8n Workflow Standards
- One workflow per major feature capability
- Clear node naming conventions
- Error handling on all external API calls
- Credentials stored securely in n8n credential manager

## Development Environment

### Required Tools
- **Docker**: Running n8n instance (already configured)
- **Git**: Version control for workflow exports and specifications
- **Claude Code CLI**: AI-assisted development environment
- **n8n**: Access via http://localhost:5678 (or configured port)
- **Text editor**: Markdown support for spec files, JSON for n8n exports

### Common Commands
```bash
# Docker
docker ps                           # Check n8n container status
docker logs <container-id>          # View n8n logs

# ai-sdd workflow
/sdd:spec-status [feature-name]     # Check spec progress
/sdd:spec-init "description"        # Initialize new specification
/sdd:spec-requirements [feature]    # Generate EARS requirements
/sdd:spec-design [feature]          # Create technical design
/sdd:spec-tasks [feature]           # Generate implementation tasks
/sdd:spec-impl [feature] [tasks]    # Implement tasks
```

## Key Technical Decisions

**n8n as Orchestration Platform**: Low-code automation platform chosen for rapid development and visual workflow management. All automation logic implemented as n8n workflows.

**Local Execution**: Runs entirely on local machine via Docker for full data control and no cloud dependencies.

**Schedule-Based Triggers**: Eight daily executions at fixed times (1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, 10PM) using n8n's Cron node.

**WhatsApp as Notification Channel**: Real-time mobile alerts for price drops, leveraging existing messaging infrastructure.

**Historical Price Tracking**: Local data storage (file-based or SQLite) to calculate averages and detect below-average prices without external dependencies.

**AI-Assisted Web Scraping**: LLM integration to intelligently extract flight prices from various website structures, providing resilience to layout changes.

**Spec-Driven Development**: All features start with EARS-formatted requirements, followed by design and tasks before n8n workflow implementation.

---
_Document standards and patterns, not every dependency_
