# Project Structure

## Organization Philosophy

**Spec-Driven n8n Workflows**: The repository organizes n8n workflow definitions (JSON exports) alongside ai-sdd specifications. Steering provides project context, specifications formalize automation features, and workflows implement them in n8n's visual format.

## Directory Patterns

### AI-SDD Framework
**Location**: `.sdd/`
**Purpose**: Contains all spec-driven development artifacts and configuration
**Pattern**:
- `.sdd/steering/` - Project context and development principles (this is project memory)
- `.sdd/specs/` - Feature specifications (requirements, design, tasks, implementation tracking)
- `.sdd/settings/` - Framework rules and templates (not part of project documentation)

### Slash Commands
**Location**: `.claude/commands/sdd/`
**Purpose**: Claude Code slash commands for ai-sdd workflow
**Pattern**: Each command corresponds to a workflow phase (init, requirements, design, tasks, impl, validate-*)

### n8n Workflows
**Location**: `/workflows/` (recommended)
**Purpose**: Exported n8n workflow JSON files
**Pattern**:
- `flight-price-monitor.json` - Main monitoring workflow
- `price-analyzer.json` - Historical data analysis workflow
- `whatsapp-notifier.json` - Notification workflow (if separated)
- Each workflow file represents a complete n8n workflow definition

### Supporting Code
**Location**: `/scripts/` or `/utils/` (if needed)
**Purpose**: Helper scripts for data processing or analysis
**Pattern**: Used within n8n Function nodes or as external dependencies

## Naming Conventions

### Specification Files
- **Requirements**: `requirements.md` - EARS-formatted business requirements (mandatory format)
- **Design**: `design.md` - Technical design document with n8n node architecture
- **Tasks**: `tasks.md` - Implementation task breakdown for workflow creation
- **Config**: `spec.json` - Specification metadata and configuration
- **Research**: `research.md` - Codebase analysis for gap validation

### n8n Workflow Files
- **Kebab-case naming**: `flight-price-monitor.json`, `price-analyzer.json`
- **Descriptive names**: Reflect workflow purpose and scope
- **Version suffix**: Optional `v2`, `v3` for major iterations
- **JSON format**: Standard n8n export format

### Steering Files
- **Core files**: `product.md`, `tech.md`, `structure.md` (standard pattern)
- **Custom files**: Domain-specific patterns (api-standards.md, testing.md, etc.)
- All files are plain Markdown for easy editing and version control

### Data Storage Files
- **Historical data**: `flight-prices-history.json` or `prices.db` (SQLite)
- **Configuration**: `config.json` for schedule and route parameters
- **Credentials**: Managed via n8n credential manager (never in repository)

## Specification Lifecycle

```
1. /sdd:spec-init "description"     → Creates .sdd/specs/{feature-name}/
2. /sdd:spec-requirements {feature} → Generates requirements.md
3. /sdd:spec-design {feature}       → Generates design.md
4. /sdd:spec-tasks {feature}        → Generates tasks.md
5. /sdd:spec-impl {feature} [tasks] → Implements and tracks in spec.json
```

## Code Organization Principles

**Context First**: Steering files provide consistent project context to AI across all specifications and implementation work.

**Approval Gates**: Human review required between requirements (EARS format), design, and tasks phases to ensure alignment.

**Traceability**: Every n8n workflow node traces back to design decisions, which trace back to EARS-formatted business requirements.

**n8n-Centric Implementation**: All automation logic lives in n8n workflows. Repository stores workflow exports, specifications, and minimal supporting scripts.

**Separation of Concerns**:
- **Workflows**: Orchestration and automation logic (n8n JSON)
- **Specifications**: Requirements, design, tasks (Markdown in `.sdd/specs/`)
- **Data**: Historical prices and state (local files, not in git)
- **Credentials**: API keys, tokens (n8n credential manager only)

---
_Document patterns, not file trees. New files following patterns shouldn't require updates_
