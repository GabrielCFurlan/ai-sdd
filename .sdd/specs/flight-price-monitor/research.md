# Research & Design Decisions

---
**Purpose**: Capture discovery findings, architectural investigations, and rationale that inform the technical design.
---

## Summary
- **Feature**: `flight-price-monitor`
- **Discovery Scope**: Complex New Feature (greenfield n8n workflow)
- **Key Findings**:
  - n8n workflow-centric architecture with visual node-based design
  - Requires AI-assisted Google Flights scraping (LLM integration for HTML parsing)
  - Local persistence (JSON/SQLite) for historical data and average calculations
  - WhatsApp Business API integration for instant notifications
  - Scheduled execution pattern with 8 daily triggers

## Research Log

### n8n Workflow Architecture
- **Context**: Determining optimal n8n workflow organization for monitoring agent
- **Sources Consulted**: Steering tech.md, n8n documentation knowledge, project requirements
- **Findings**:
  - Single monolithic workflow vs modular sub-workflows trade-off
  - n8n excels at visual orchestration but can become complex with >50 nodes
  - Workflow splitting based on functional boundaries (search, analyze, notify)
  - State management via n8n global variables or external storage
- **Implications**:
  - Recommend modular approach: main orchestrator + specialized sub-workflows
  - Enables parallel development and easier testing
  - Aligns with steering principle: "One workflow per major feature capability"

### Google Flights Data Extraction
- **Context**: Reliable method to extract flight prices from Google Flights
- **Sources Consulted**: Requirements (Req 2), steering tech stack (AI-assisted web scraping)
- **Findings**:
  - Google Flights uses dynamic JavaScript rendering (SPA)
  - HTTP Request node alone insufficient - requires browser automation or AI parsing
  - Options:
    1. Puppeteer/Playwright via n8n's Execute Command/Code node
    2. LLM-based HTML structure analysis and extraction
    3. Third-party flight API (out of scope per requirements)
  - AI-assisted extraction provides resilience to page structure changes
- **Implications**:
  - Use n8n HTTP Request + Function node with LLM API call for extraction
  - Extract specific elements: departure/arrival airports, dates, price (BRL)
  - Timeout handling critical (Req 2 error handling)

### Historical Data Storage Strategy
- **Context**: Persistence mechanism for price history and average calculations
- **Sources Consulted**: Requirements (Req 3), steering tech.md (local storage)
- **Findings**:
  - JSON file: Simple, human-readable, max ~10MB before performance degrades
  - SQLite: Structured queries, indexing, suitable for >10MB datasets
  - n8n filesystem access via Code/Execute node or external mount
  - Schema: `{ timestamp, departure_airport, arrival_airport, departure_date, arrival_date, price_brl, source }`
- **Implications**:
  - Start with JSON for simplicity (Req 3 allows JSON or SQLite)
  - Include SQLite migration path if data grows
  - Store in mounted Docker volume for persistence across container restarts
  - Backup strategy for corruption recovery (Req 3 error handling)

### WhatsApp Notification Integration
- **Context**: Delivery mechanism for below-average price alerts
- **Sources Consulted**: Requirements (Req 6), n8n integration capabilities
- **Findings**:
  - WhatsApp Business API requires:
    - Business account registration
    - Phone number verification
    - API credentials (stored in n8n credential manager per Req 8)
  - n8n has built-in WhatsApp Business API node
  - Message format: Text with structured data (route, prices, savings, emoji)
  - Rate limits and retry logic required (Req 7)
- **Implications**:
  - Use n8n WhatsApp node with credential manager
  - Format: "🛫 Deal Alert!\nRoute: VCP → YVR\nPrice: R$ 2,500 (avg R$ 3,200)\nSavings: R$ 700 (22%)"
  - Individual messages per deal (Req 6 alternative flow)
  - Error logging without blocking workflow continuation

### Price Average Calculation Logic
- **Context**: Algorithm for computing route-specific averages
- **Sources Consulted**: Requirements (Req 4, 5)
- **Findings**:
  - Per-route calculation: VCP-YVR and GRU-YVR independent
  - Minimum 3 data points required for statistical validity
  - All prices in BRL (no currency conversion needed)
  - Below-average detection: `current_price < average_price` (strict inequality)
- **Implications**:
  - n8n Function node to compute average from historical data array
  - Filter invalid/corrupted entries before calculation (Req 4 error handling)
  - Skip notification if <3 data points exist

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| Monolithic Workflow | Single n8n workflow with all logic | Simple deployment, single point of monitoring | Complex visual layout, harder to test components | Not recommended for 8 requirements |
| Modular Sub-Workflows | Main orchestrator calling specialized sub-workflows | Clear separation of concerns, parallel development, easier testing | Requires workflow coordination, potential state passing complexity | **Selected** - aligns with steering and complexity |
| Event-Driven (n8n Webhooks) | Workflows triggered by events | Loose coupling, scalable | Adds complexity for simple scheduled task | Overkill for this use case |

## Design Decisions

### Decision: Modular n8n Workflow Architecture
- **Context**: Managing complexity of 8 requirements across scheduling, scraping, analysis, storage, notification
- **Alternatives Considered**:
  1. Single monolithic workflow - simple but unmaintainable at scale
  2. Modular sub-workflows - clear boundaries, parallel work
  3. Microservices with n8n orchestration - over-engineered for local agent
- **Selected Approach**: Modular sub-workflows with main orchestrator
  - **Main Workflow**: Scheduled trigger + orchestration logic
  - **Sub-Workflow 1**: Google Flights data collection (Req 1, 2)
  - **Sub-Workflow 2**: Price analysis and storage (Req 3, 4, 5)
  - **Sub-Workflow 3**: WhatsApp notification delivery (Req 6)
  - **Cross-cutting**: Configuration loading (Req 8), error handling (Req 7)
- **Rationale**:
  - Aligns with steering: "One workflow per major feature capability"
  - Enables component-level testing
  - Supports parallel development of sub-workflows
  - Clear requirement-to-workflow mapping
- **Trade-offs**:
  - Benefits: Maintainability, testability, clarity
  - Compromises: Slight overhead in workflow coordination
- **Follow-up**: Validate n8n sub-workflow invocation performance in testing phase

### Decision: JSON-First Storage with SQLite Migration Path
- **Context**: Req 3 allows JSON or SQLite; need to balance simplicity with scalability
- **Alternatives Considered**:
  1. JSON only - simple but performance issues at scale
  2. SQLite only - more complex setup for small datasets
  3. JSON with migration to SQLite when needed
- **Selected Approach**: JSON-first with documented SQLite migration
  - Start with JSON file storage (simple schema, human-readable)
  - Monitor file size; migrate to SQLite if exceeds 10MB
  - SQLite migration script prepared in advance
- **Rationale**:
  - Early iteration benefits from JSON simplicity
  - Steering emphasizes local lightweight storage
  - Requirements allow both options
- **Trade-offs**:
  - Benefits: Fast initial development, easy debugging
  - Compromises: May require migration work later
- **Follow-up**: Include SQLite migration task in future backlog

### Decision: AI-Assisted HTML Extraction via LLM API
- **Context**: Google Flights requires dynamic content parsing, steering mandates AI-assisted extraction
- **Alternatives Considered**:
  1. Puppeteer/Playwright browser automation - heavy, requires headless browser
  2. Direct HTTP + CSS selectors - fragile to page changes
  3. LLM-based HTML parsing - resilient, aligns with steering
- **Selected Approach**: n8n HTTP Request + Function node calling LLM API for structured extraction
  - Fetch Google Flights HTML via HTTP Request node
  - Pass HTML to LLM with structured prompt for data extraction
  - Parse LLM JSON response for flight data (airports, dates, price)
- **Rationale**:
  - Steering explicitly specifies "AI-assisted web scraping"
  - LLM provides resilience to Google Flights layout changes
  - No additional browser dependencies in Docker container
- **Trade-offs**:
  - Benefits: Resilient, aligns with project goals, lightweight
  - Compromises: LLM API dependency, potential cost per scrape
- **Follow-up**: Implement LLM prompt engineering for reliable extraction, monitor API costs

## Risks & Mitigations
- **Risk 1: Google Flights anti-scraping measures** → Mitigation: Implement request throttling, user-agent rotation, graceful fallback on failure (Req 2 error handling)
- **Risk 2: LLM extraction reliability** → Mitigation: Validate extracted data schema, log parsing failures, implement retry with adjusted prompts
- **Risk 3: WhatsApp API rate limits** → Mitigation: Queue notifications, respect rate limits, exponential backoff retry (Req 7)
- **Risk 4: Historical data corruption** → Mitigation: Backup strategy, schema validation on read, recovery workflow (Req 3 error handling)
- **Risk 5: Workflow execution timing overlap** → Mitigation: n8n workflow concurrency settings, ensure previous execution completes before next trigger

## References
- [n8n Official Documentation](https://docs.n8n.io/) - Workflow design patterns and node reference
- [WhatsApp Business API Documentation](https://developers.facebook.com/docs/whatsapp/) - Integration requirements and rate limits
- [EARS Requirements Format](https://alistair.cockburn.us/coming-soon/) - Requirements syntax reference (steering tech.md)
- Project Steering Documents: `.sdd/steering/tech.md`, `structure.md`, `product.md` - Project context and decisions
