# Technical Design Document: Flight Price Monitor

## Overview

The Flight Price Monitor is an AI-powered n8n automation agent that continuously tracks flight prices from Brazilian airports (Viracopos-VCP and Guarulhos-GRU) to Vancouver (YVR), maintaining historical data to identify below-average deals and deliver instant WhatsApp notifications.

**Purpose**: This feature delivers automated flight price intelligence to travelers planning Brazil-Canada trips, eliminating manual price checking through scheduled monitoring and smart deal detection.

**Users**: Individual travelers will utilize this for personal travel planning, receiving mobile alerts when favorable pricing opportunities arise.

**Impact**: Introduces a new local automation agent running on n8n platform via Docker, with no existing system dependencies.

### Goals
- Automated price monitoring: 8 daily searches at predetermined times
- Intelligent deal detection: Historical average calculation and below-average price identification
- Instant notifications: WhatsApp alerts with savings details
- Resilient operation: Graceful error handling and continuous execution despite transient failures

### Non-Goals
- Multi-user support or tenant isolation
- Price prediction or forecasting algorithms
- Integration with booking systems
- Support for multiple destination cities or dynamic route configuration
- Cloud deployment or distributed architecture

## Architecture

> Detailed discovery notes and trade-off analysis available in `research.md`. This section captures the selected architecture and key decisions.

### Architecture Pattern & Boundary Map

**Selected Pattern**: Modular n8n Workflow Architecture with functional boundaries

```mermaid
graph TB
    subgraph "n8n Docker Container"
        MainWorkflow[Main Orchestrator Workflow]
        subgraph "Sub-Workflows"
            CollectorWF[Data Collector Sub-Workflow]
            AnalyzerWF[Price Analyzer Sub-Workflow]
            NotifierWF[Notification Delivery Sub-Workflow]
        end
        CredMgr[n8n Credential Manager]
    end

    subgraph "External Systems"
        GoogleFlights[Google Flights]
        WhatsAppAPI[WhatsApp Business API]
        LLM[LLM API for Extraction]
    end

    subgraph "Local Storage"
        PriceData[(Historical Price Data JSON/SQLite)]
        ConfigData[(Configuration)]
    end

    MainWorkflow -->|Schedule Trigger| CollectorWF
    CollectorWF -->|HTTP Request| GoogleFlights
    CollectorWF -->|AI Extraction| LLM
    CollectorWF -->|Price Data| AnalyzerWF
    AnalyzerWF -->|Read/Write| PriceData
    AnalyzerWF -->|Deal Detected| NotifierWF
    NotifierWF -->|Auth| CredMgr
    NotifierWF -->|Send Message| WhatsAppAPI
    MainWorkflow -->|Load Config| ConfigData
```

**Architecture Integration**:
- **Selected pattern**: Modular sub-workflow composition (rationale: clear separation of concerns for complex monitoring logic)
- **Domain/feature boundaries**: Separated by function - data collection, analysis, notification - preventing workflow complexity
- **Existing patterns preserved**: N/A (greenfield)
- **New components rationale**:
  - Main Orchestrator: Centralized scheduling and error recovery coordination
  - Data Collector: Isolates external scraping dependencies and AI integration
  - Price Analyzer: Encapsulates business logic for averages and deal detection
  - Notification Delivery: Manages WhatsApp API integration independently
- **Steering compliance**: Aligns with "one workflow per major feature capability" and n8n-centric implementation principles

### Technology Stack & Alignment

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| **Automation Platform** | n8n (latest via Docker) | Visual workflow orchestration, scheduling, sub-workflow execution | Self-hosted local instance per steering |
| **Runtime** | Docker containerized environment | Isolation, persistence, local execution | Already configured per steering |
| **Language** | JavaScript/TypeScript (n8n native) | Function node logic, data transformation | n8n built-in execution environment |
| **AI Integration** | LLM API (GPT-4/Claude) | Intelligent HTML parsing for Google Flights data extraction | Resilience to page structure changes |
| **Messaging** | WhatsApp Business API | Deal alert delivery | Credentials via n8n credential manager |
| **Data / Storage** | JSON file (migrate to SQLite if >10MB) | Historical price persistence, average calculation data | Local filesystem mount in Docker |
| **Web Scraping** | n8n HTTP Request node + LLM extraction | Google Flights price retrieval | AI-assisted per steering requirements |

**Key Alignment**:
- All choices align with steering tech.md specifications
- Local execution (no cloud dependencies) maintained
- n8n-centric workflow design preserved
- AI-assisted scraping implemented as mandated

## System Flows

### Main Monitoring Flow

```mermaid
sequenceDiagram
    participant Scheduler as n8n Cron Trigger
    participant Main as Main Orchestrator
    participant Collector as Data Collector WF
    participant GF as Google Flights
    participant LLM as LLM API
    participant Analyzer as Price Analyzer WF
    participant Storage as Price Data Store
    participant Notifier as Notification WF
    participant WA as WhatsApp API

    Scheduler->>Main: Trigger (8x daily)
    Main->>Main: Load Configuration
    loop For each route (VCP-YVR, GRU-YVR)
        Main->>Collector: Execute with route params
        Collector->>GF: HTTP GET (with route query)
        GF-->>Collector: HTML response
        Collector->>LLM: Extract flight data (structured prompt)
        LLM-->>Collector: JSON {airports, dates, price_brl}
        Collector-->>Main: Price data
        Main->>Analyzer: Execute with price data
        Analyzer->>Storage: Read historical data
        Storage-->>Analyzer: Price history array
        Analyzer->>Analyzer: Calculate average (if >=3 points)
        alt Price < Average
            Analyzer->>Analyzer: Prepare notification data
            Analyzer->>Notifier: Execute with deal info
            Notifier->>WA: Send WhatsApp message
            WA-->>Notifier: Delivery confirmation
        end
        Analyzer->>Storage: Append new price data
    end
    Main->>Main: Log execution summary
```

**Key Flow Decisions**:
- Sequential route processing to avoid Google Flights rate limits
- LLM extraction happens inline to maintain data freshness
- Storage operations (read, calculate, write) atomic per route
- Notification delivery asynchronous with error tolerance (non-blocking)

### Error Handling Flow

```mermaid
flowchart TB
    Start[Workflow Execution Start] --> CheckConfig{Configuration Valid?}
    CheckConfig -->|No| DefaultConfig[Load Default Config] --> LogConfigWarn[Log Warning]
    CheckConfig -->|Yes| ProcessRoutes[Process Routes]
    LogConfigWarn --> ProcessRoutes

    ProcessRoutes --> FetchPrice[Fetch Price from Google Flights]
    FetchPrice -->|Success| ExtractData[LLM Extract Data]
    FetchPrice -->|Timeout/Error| LogFetchError[Log Error] --> NextRoute[Continue Next Route]

    ExtractData -->|Success| ValidateData{Data Valid?}
    ExtractData -->|LLM Failure| LogLLMError[Log LLM Error] --> RetryLLM{Retry < 3?}
    RetryLLM -->|Yes| ExtractData
    RetryLLM -->|No| NextRoute

    ValidateData -->|Yes| StoreData[Store to Historical DB]
    ValidateData -->|No| LogInvalidData[Log Invalid Data] --> NextRoute

    StoreData -->|Success| CalcAvg[Calculate Average]
    StoreData -->|Failure| LogStoreError[Log Storage Error] --> CalcAvg

    CalcAvg -->|>=3 Points| CheckDeal{Price < Avg?}
    CalcAvg -->|<3 Points| LogInsufficient[Log Insufficient Data] --> NextRoute

    CheckDeal -->|Yes| SendNotif[Send WhatsApp Notification]
    CheckDeal -->|No| NextRoute

    SendNotif -->|Success| NextRoute
    SendNotif -->|Failure| LogNotifError[Log Notification Error] --> NextRoute

    NextRoute -->|More Routes| ProcessRoutes
    NextRoute -->|Done| End[Workflow Complete]
```

**Error Strategy**: Isolated component failures with continue-on-error pattern. Critical errors log and skip current cycle; transient errors retry with exponential backoff.

## n8n Implementation Guide for Beginners

> This section provides concrete n8n workflow structure guidance for developers new to the platform.

### Workflow Files Structure

The system consists of 4 separate n8n workflow files:

1. **`main-orchestrator.json`** - Entry point with schedule trigger
2. **`data-collector.json`** - Google Flights scraping and Gemini extraction
3. **`price-analyzer.json`** - Storage, average calculation, deal detection
4. **`notification-delivery.json`** - WhatsApp message sending

### Main Orchestrator Workflow (main-orchestrator.json)

**Node Sequence**:
```
[Cron Trigger] → [Set Config] → [Loop Routes] → [Execute Data Collector] → [Execute Price Analyzer] → [Log Summary]
```

**Node Details**:

1. **Cron Trigger Node** (`Schedule Trigger`)
   - Type: `n8n-nodes-base.scheduleTrigger`
   - Settings: Cron expression `0 1,4,6,9,12,16,19,22 * * *`
   - Timezone: `America/Sao_Paulo`

2. **Set Config Node** (`Set`)
   - Type: `n8n-nodes-base.set`
   - Purpose: Define routes array and configuration
   - Output:
     ```json
     {
       "routes": [
         {"departure": "VCP", "arrival": "YVR"},
         {"departure": "GRU", "arrival": "YVR"}
       ],
       "whatsappRecipient": "+5511999999999"
     }
     ```

3. **Loop Routes Node** (`Loop Over Items`)
   - Type: `n8n-nodes-base.splitInBatches`
   - Settings: Batch size = 1 (process routes sequentially)

4. **Execute Data Collector Node** (`Execute Workflow`)
   - Type: `n8n-nodes-base.executeWorkflow`
   - Settings:
     - Source: `Database` (select data-collector workflow)
     - Parameters to pass: `{{ $json.departure }}`, `{{ $json.arrival }}`
     - Wait for completion: `true`
     - Continue on fail: `true` (isolated error handling)

5. **Execute Price Analyzer Node** (`Execute Workflow`)
   - Type: `n8n-nodes-base.executeWorkflow`
   - Settings:
     - Source: `Database` (select price-analyzer workflow)
     - Parameters: Pass Data Collector output + route info
     - Continue on fail: `true`

6. **Log Summary Node** (`Function`)
   - Type: `n8n-nodes-base.function`
   - Purpose: Console logging for execution summary

**Error Handling**: Enable "Continue On Fail" on all Execute Workflow nodes. Add Error Trigger node at workflow level to catch critical failures.

---

### Data Collector Sub-Workflow (data-collector.json)

**Node Sequence**:
```
[Workflow Trigger] → [Build Google Flights URL] → [HTTP Request] → [HTTP Request Gemini] → [Validate Response] → [Return Output]
```

**Node Details**:

1. **Workflow Trigger Node** (`Execute Workflow Trigger`)
   - Type: `n8n-nodes-base.executeWorkflowTrigger`
   - Input parameters: `departure`, `arrival` (received from parent workflow)

2. **Build Google Flights URL Node** (`Set`)
   - Type: `n8n-nodes-base.set`
   - Purpose: Construct search URL with route parameters
   - Example output: `https://www.google.com/travel/flights?gl=BR&hl=en&tfs=...`

3. **HTTP Request Node** (`HTTP Request`)
   - Type: `n8n-nodes-base.httpRequest`
   - Settings:
     - Method: `GET`
     - URL: `{{ $json.googleFlightsUrl }}`
     - Timeout: `60000` (60 seconds)
     - Response Format: `String` (HTML)
     - Retry on fail: `true`, 3 attempts, exponential backoff

4. **HTTP Request Gemini Node** (`HTTP Request`)
   - Type: `n8n-nodes-base.httpRequest`
   - Settings:
     - Method: `POST`
     - URL: `https://generativelanguage.googleapis.com/v1/models/gemini-pro:generateContent?key={{$credentials.geminiApi.apiKey}}`
     - Headers: `Content-Type: application/json`
     - Body (JSON):
       ```json
       {
         "contents": [{
           "parts": [{
             "text": "Extract flight price data from the following Google Flights HTML.\nReturn only valid JSON with this exact schema:\n{\n  \"departureAirport\": \"VCP\",\n  \"arrivalAirport\": \"YVR\",\n  \"departureDate\": \"2026-04-15\",\n  \"arrivalDate\": \"2026-04-22\",\n  \"priceBRL\": 2500,\n  \"currency\": \"BRL\"\n}\n\nHTML:\n{{ $json.html }}\n\nRules:\n- Extract the LOWEST price displayed if multiple options exist\n- All prices MUST be in BRL (Brazilian Real)\n- Return null if no valid flight data found\n- Include both departure and arrival dates"
           }]
         }]
       }
       ```
     - Retry on fail: `true`, 3 attempts

5. **Validate Response Node** (`Function`)
   - Type: `n8n-nodes-base.function`
   - Purpose: Parse Gemini response, extract JSON, validate schema and business rules
   - JavaScript code validates:
     - Schema completeness
     - Price range (500-15000 BRL)
     - Date consistency (arrival > departure)
     - Airport codes match input
     - Currency = "BRL"

6. **Return Output Node** (`Respond to Workflow`)
   - Type: `n8n-nodes-base.respondToWorkflow`
   - Returns: Validated `FlightPriceData` object or error

**Error Handling**: Each HTTP Request has retry enabled. Validation node throws errors for invalid data (caught by parent workflow's continue-on-fail).

---

### Price Analyzer Sub-Workflow (price-analyzer.json)

**Node Sequence**:
```
[Workflow Trigger] → [Read Price History File] → [Calculate Average] → [Detect Deal] → [Branch: Deal?]
                                                                                    ↓
                                                                      [Yes: Execute Notifier] → [Append to History]
                                                                                    ↓
                                                                      [No: Append to History]
```

**Node Details**:

1. **Workflow Trigger Node** (`Execute Workflow Trigger`)
   - Input parameters: `priceData` (FlightPriceData object from Data Collector)

2. **Read Price History File Node** (`Read Binary File`)
   - Type: `n8n-nodes-base.readBinaryFile`
   - Settings:
     - File path: `/data/flight-prices-history.json`
     - Continue on fail: `true` (if file doesn't exist, start fresh)

3. **Calculate Average Node** (`Function`)
   - Type: `n8n-nodes-base.function`
   - Purpose: Load JSON, filter by route, calculate average from historical prices
   - JavaScript logic:
     ```javascript
     const history = JSON.parse($input.first().binary.data.toString());
     const route = `${$json.departure}-${$json.arrival}`;
     const routePrices = history.routes[route] || [];

     if (routePrices.length < 3) {
       return { average: null, insufficient: true };
     }

     const validPrices = routePrices.filter(p => p.priceBRL > 0);
     const average = validPrices.reduce((sum, p) => sum + p.priceBRL, 0) / validPrices.length;
     return { average, currentPrice: $json.priceBRL };
     ```

4. **Detect Deal Node** (`Function`)
   - Type: `n8n-nodes-base.function`
   - Purpose: Compare current price to average, prepare DealInfo if below average

5. **Branch Node** (`IF`)
   - Type: `n8n-nodes-base.if`
   - Condition: `{{ $json.dealDetected }} === true`
   - True branch: Execute Notifier
   - Both branches: Proceed to Append

6. **Execute Notifier Node** (`Execute Workflow`)
   - Type: `n8n-nodes-base.executeWorkflow`
   - Trigger only on true branch
   - Parameters: Pass `DealInfo` object

7. **Append to History Node** (`Function` + `Write Binary File`)
   - Type: `n8n-nodes-base.function` → `n8n-nodes-base.writeBinaryFile`
   - Purpose: Add new price entry to JSON, write back to file
   - Settings (Write Binary File):
     - File path: `/data/flight-prices-history.json`
     - Append: `false` (overwrite with updated JSON)

**Error Handling**: Read failures handled by starting fresh history. Write failures logged but don't block execution.

---

### Notification Delivery Sub-Workflow (notification-delivery.json)

**Node Sequence**:
```
[Workflow Trigger] → [Format Message] → [WhatsApp Node] → [Log Success]
```

**Node Details**:

1. **Workflow Trigger Node** (`Execute Workflow Trigger`)
   - Input parameters: `dealInfo` (DealInfo object)

2. **Format Message Node** (`Function`)
   - Type: `n8n-nodes-base.function`
   - Purpose: Build message string from DealInfo template
   - Output example:
     ```
     🛫 Flight Deal Alert!

     Route: VCP → YVR
     Current Price: R$ 2,500
     Average Price: R$ 3,200

     💰 Savings: R$ 700 (22% off)

     Dates: 2026-04-15 - 2026-04-22
     ```

3. **WhatsApp Node** (`WhatsApp Business`)
   - Type: `n8n-nodes-base.whatsApp` (or HTTP Request to WhatsApp Business API)
   - Settings:
     - Credential: `{{$credentials.whatsappApi}}`
     - Recipient: From configuration (passed from main workflow)
     - Message: `{{ $json.formattedMessage }}`
     - Retry on fail: `true`, 2 attempts

4. **Log Success Node** (`Function`)
   - Type: `n8n-nodes-base.function`
   - Purpose: Console log confirmation

**Error Handling**: WhatsApp failures logged but don't propagate (continue-on-fail in parent).

---

### Key n8n Concepts for This Project

**Parameter Passing Between Workflows**:
- Parent workflow uses "Execute Workflow" node
- Child workflow starts with "Execute Workflow Trigger"
- Data passed via node settings: `{{ $json.fieldName }}`
- Child returns data via "Respond to Workflow" node

**Error Isolation Pattern**:
- Enable "Continue On Fail" on Execute Workflow nodes in main orchestrator
- This ensures one route failure doesn't stop other routes
- Use Error Trigger node to catch workflow-level failures

**File I/O for Storage**:
- Use `Read Binary File` and `Write Binary File` nodes
- Mount Docker volume to `/data` directory for persistence
- JSON parsing/stringifying done in Function nodes

**Credentials Management**:
- Never hardcode API keys in workflow JSON
- Use n8n credential manager: Settings → Credentials → Add Credential
- Reference in nodes: `{{$credentials.credentialName.fieldName}}`
- Required credentials: `geminiApi`, `whatsappApi`

**Testing Workflows**:
- Manual execution: Click "Execute Workflow" button in n8n editor
- Test individual sub-workflows independently before integrating
- Use "Function" nodes to log intermediate data: `console.log($json)`
- Check execution logs in n8n UI for debugging

---

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 1 | Scheduled flight price search 8x daily | Main Orchestrator Workflow (Cron Trigger) | Schedule Config | Main Monitoring Flow |
| 2 | Google Flights data collection with AI extraction | Data Collector Sub-Workflow, LLM Integration | HTTP Contract, LLM API Contract | Main Monitoring Flow |
| 3 | Historical price data storage | Price Analyzer Sub-Workflow, Storage Module | Storage Interface, Price Data Schema | Main Monitoring Flow |
| 4 | Price average calculation per route | Price Analyzer Sub-Workflow | Calculation Service | Main Monitoring Flow |
| 5 | Below-average price detection | Price Analyzer Sub-Workflow | Deal Detection Logic | Main Monitoring Flow |
| 6 | WhatsApp notification delivery | Notification Delivery Sub-Workflow | WhatsApp API Contract | Main Monitoring Flow |
| 7 | Error handling and resilience | All Workflows (cross-cutting concern) | Error Logging Interface | Error Handling Flow |
| 8 | System configuration | Main Orchestrator, Config Module | Configuration Schema | Main Monitoring Flow |

## Components and Interfaces

### Summary Table

| Component | Domain/Layer | Intent | Req Coverage | Key Dependencies (P0/P1) | Contracts |
|-----------|--------------|--------|--------------|--------------------------|-----------|
| Main Orchestrator Workflow | Orchestration | Schedule execution and coordinate sub-workflows | 1, 7, 8 | Data Collector (P0), Config Module (P0) | Service, State |
| Data Collector Sub-Workflow | Data Acquisition | Fetch and extract flight prices from Google Flights | 2, 7 | Google Flights (P0), LLM API (P0) | Service, API |
| Price Analyzer Sub-Workflow | Business Logic | Calculate averages, detect deals, manage historical data | 3, 4, 5, 7 | Storage Module (P0), Data Collector (P1) | Service, State |
| Notification Delivery Sub-Workflow | External Integration | Send WhatsApp alerts for detected deals | 6, 7 | WhatsApp API (P0), Credential Manager (P0) | Service, API |
| Storage Module | Data Persistence | Read/write historical price data | 3, 7 | Local Filesystem (P0) | Batch, State |
| Configuration Module | System Config | Load and validate configuration parameters | 8, 7 | n8n Workflow Variables (P0) | State |

### Orchestration Layer

#### Main Orchestrator Workflow

| Field | Detail |
|-------|--------|
| Intent | Coordinate scheduled price monitoring execution across all routes and sub-workflows |
| Requirements | 1, 7, 8 |
| Owner / Reviewers | Development Team |

**Responsibilities & Constraints**
- Primary responsibility: Schedule management (8 daily triggers), sub-workflow invocation sequencing, error recovery coordination
- Domain boundary: Orchestration logic only - delegates all data operations to sub-workflows
- Transaction scope: Per-route processing with isolated error handling

**Dependencies**
- Outbound: Data Collector Sub-Workflow — price retrieval execution (P0)
- Outbound: Price Analyzer Sub-Workflow — data storage and analysis (P0)
- Outbound: Notification Delivery Sub-Workflow — alert delivery (P1, can fail without blocking)
- Outbound: Configuration Module — route and schedule parameters (P0)

**Contracts**: Service [x] / State [x]

##### Service Interface
```typescript
interface MainOrchestratorService {
  // n8n workflow interface (implicit via n8n platform)
  execute(trigger: ScheduleTrigger): ExecutionResult;
  executeManual(routes?: RouteConfig[]): ExecutionResult;
}

interface ScheduleTrigger {
  scheduledTime: string;  // Cron expression: "0 1,4,6,9,12,16,19,22 * * *"
  timezone: string;        // "America/Sao_Paulo"
}

interface ExecutionResult {
  status: "success" | "partial" | "failed";
  routesProcessed: number;
  routesFailed: number;
  dealsDetected: number;
  errors: ExecutionError[];
}

interface ExecutionError {
  component: string;
  route?: RouteConfig;
  message: string;
  timestamp: string;
}
```

- **Preconditions**: n8n instance running, configuration loaded, sub-workflows deployed
- **Postconditions**: All routes processed (or logged as failed), execution summary logged
- **Invariants**: Never blocks on individual route failure, always proceeds to next scheduled execution

##### State Management
- **State model**: Workflow execution state (n8n native), configuration loaded at runtime
- **Persistence & consistency**: Stateless between executions, configuration reloaded on each trigger
- **Concurrency strategy**: Single execution at a time (n8n workflow concurrency = 1)

**Implementation Notes**
- **Integration**: Uses n8n Execute Workflow node to invoke sub-workflows
- **Validation**: Configuration validation on load; default values for missing config
- **Risks**: Workflow execution overlap if previous cycle exceeds schedule interval (mitigated by concurrency limit)

---

### Data Acquisition Layer

#### Data Collector Sub-Workflow

| Field | Detail |
|-------|--------|
| Intent | Retrieve flight price data from Google Flights using AI-assisted HTML extraction |
| Requirements | 2, 7 |

**Responsibilities & Constraints**
- Primary responsibility: HTTP request to Google Flights, LLM-based data extraction, schema validation
- Domain boundary: Data collection only - no storage or analysis logic
- Transaction scope: Single route per invocation

**Dependencies**
- External: Google Flights (https://www.google.com/travel/flights) — flight price source (P0)
- External: LLM API (GPT-4/Claude) — HTML parsing and structured extraction (P0)
- Outbound: Main Orchestrator — return extracted price data (P0)

**Contracts**: Service [x] / API [x]

##### Service Interface
```typescript
interface DataCollectorService {
  collectPrice(route: RouteConfig): Result<FlightPriceData, CollectionError>;
}

interface RouteConfig {
  departureAirport: AirportCode;  // "VCP" | "GRU"
  arrivalAirport: AirportCode;    // "YVR"
  searchDate?: string;             // ISO date, defaults to today
}

interface FlightPriceData {
  departureAirport: string;
  arrivalAirport: string;
  departureDate: string;          // ISO date
  arrivalDate: string;            // ISO date
  priceBRL: number;
  currency: "BRL";
  source: "GoogleFlights";
  extractedAt: string;            // ISO timestamp
}

type CollectionError =
  | { type: "NetworkError"; details: string }
  | { type: "TimeoutError"; details: string }
  | { type: "ExtractionError"; details: string }
  | { type: "ValidationError"; fields: string[] };
```

- **Preconditions**: Valid route configuration, Google Flights accessible, LLM API credentials available
- **Postconditions**: FlightPriceData returned or CollectionError logged
- **Invariants**: Always returns within configured timeout (default 60s), never mutates state

##### API Contract

**Google Flights HTTP Request**

| Method | Endpoint | Request | Response | Errors |
|--------|----------|---------|----------|--------|
| GET | `https://www.google.com/travel/flights?gl=BR&hl=en` | Query params: tfs (origin, dest, date) | HTML page | 200 OK, 429 Rate Limit, 503 Unavailable, Timeout |

**LLM Extraction API (Gemini)**

| Method | Endpoint | Request | Response | Errors |
|--------|----------|---------|----------|--------|
| POST | `https://generativelanguage.googleapis.com/v1/models/gemini-pro:generateContent` | `{ contents: [{ parts: [{ text: ExtractionPrompt }] }] }` | `{ candidates: [{ content: { parts: [{ text: JSON }] } }] }` | 400 Bad Request, 401 Unauthorized, 429 Rate Limit, 500 Server Error |

**API Details**:
- **Provider**: Google Gemini API (gemini-pro model)
- **Cost**: Free tier (60 requests/minute, 1500 requests/day) - sufficient for 16 calls/day (8 executions × 2 routes)
- **Authentication**: API key via n8n credential manager (`{{$credentials.geminiApi.apiKey}}`)
- **Rate Limits**: 60 RPM easily accommodates sequential processing
- **Endpoint Documentation**: https://ai.google.dev/api/rest/v1/models/generateContent

**Extraction Prompt Structure**:
```
Extract flight price data from the following Google Flights HTML.
Return only valid JSON with this exact schema:
{
  "departureAirport": "VCP",
  "arrivalAirport": "YVR",
  "departureDate": "2026-04-15",
  "arrivalDate": "2026-04-22",
  "priceBRL": 2500,
  "currency": "BRL"
}

HTML:
[truncated HTML content]

Rules:
- Extract the LOWEST price displayed if multiple options exist
- All prices MUST be in BRL (Brazilian Real)
- Return null if no valid flight data found
- Include both departure and arrival dates
```

**Enhanced Validation Strategy**
- **Schema Validation**: Basic structure check (all required fields present, correct types)
- **Business Logic Validation**:
  - Price range check: 500 ≤ priceBRL ≤ 15000 (reasonable Brazil-Canada flight range)
  - Date consistency: arrivalDate > departureDate
  - Airport code validation: matches configured routes (VCP/GRU → YVR)
  - Currency enforcement: currency field must equal "BRL"
- **Extraction Quality Check**: If validation fails 3 consecutive times for a route, log critical error and alert for manual review

**Implementation Notes**
- **Integration**: n8n HTTP Request node → n8n HTTP Request node (Gemini API) → n8n Function node (validation) → Output
- **Validation**: Multi-layer validation (schema → business rules → consistency checks)
- **Cost Analysis**: Free tier covers all usage (16 calls/day << 1500 daily limit)
- **Risks**:
  - Google Flights anti-scraping measures (mitigated by user-agent rotation, request throttling)
  - Gemini extraction inaccuracy (mitigated by enhanced validation, retry logic, structured prompt)
  - Free tier quota exhaustion unlikely but monitored via error logging

---

### Business Logic Layer

#### Price Analyzer Sub-Workflow

| Field | Detail |
|-------|--------|
| Intent | Store historical prices, calculate route-specific averages, detect below-average deals |
| Requirements | 3, 4, 5, 7 |

**Responsibilities & Constraints**
- Primary responsibility: Historical data management, average calculation, deal detection logic
- Domain boundary: Business logic and data persistence - no external API calls
- Transaction scope: Atomic per-route operations (read-calculate-write)

**Dependencies**
- Inbound: Main Orchestrator — receives price data from Data Collector (P0)
- Outbound: Storage Module — read/write historical price data (P0)
- Outbound: Notification Delivery Sub-Workflow — trigger on deal detected (P1)

**Contracts**: Service [x] / Batch [x] / State [x]

##### Service Interface
```typescript
interface PriceAnalyzerService {
  analyzePriceAndStore(priceData: FlightPriceData): AnalysisResult;
  calculateAverage(route: RouteConfig): Result<number, CalculationError>;
}

interface AnalysisResult {
  stored: boolean;
  averagePrice?: number;
  dealDetected: boolean;
  dealInfo?: DealInfo;
  errors: string[];
}

interface DealInfo {
  route: string;                  // "VCP→YVR"
  currentPrice: number;
  averagePrice: number;
  savingsAmount: number;
  savingsPercentage: number;
}

type CalculationError =
  | { type: "InsufficientData"; pointCount: number }
  | { type: "CorruptedData"; details: string };
```

- **Preconditions**: Valid FlightPriceData input, storage accessible
- **Postconditions**: Price data stored (or error logged), average calculated if >=3 points, deal detected and notification triggered if applicable
- **Invariants**: Always attempts storage even if calculation fails, never blocks on notification delivery failure

##### Batch / Job Contract
- **Trigger**: Invoked by Main Orchestrator after successful data collection
- **Input / validation**: FlightPriceData schema validated (already done in Data Collector)
- **Output / destination**: Updated historical data file, optional DealInfo to Notification Delivery
- **Idempotency & recovery**: Duplicate price entries prevented by timestamp+route uniqueness check; corrupted data file recovery via backup restoration (Req 3 error handling)

##### State Management
- **State model**: Historical price data array per route, in-memory during calculation
- **Persistence & consistency**: Append-only JSON writes for data integrity; atomic file operations
- **Concurrency strategy**: Single-threaded per route (n8n function node execution)

**Implementation Notes**
- **Integration**: n8n Function node for calculation logic, n8n Read/Write Binary Data nodes for storage
- **Validation**: Filter invalid entries (null prices, missing fields) before average calculation
- **Risks**: JSON file growth (mitigated by monitoring, SQLite migration path documented); data corruption (mitigated by backup strategy)

---

### External Integration Layer

#### Notification Delivery Sub-Workflow

| Field | Detail |
|-------|--------|
| Intent | Send WhatsApp messages for detected flight deals with savings details |
| Requirements | 6, 7 |

**Responsibilities & Constraints**
- Primary responsibility: Format notification message, authenticate with WhatsApp API, deliver alert
- Domain boundary: Notification delivery only - no business logic or data storage
- Transaction scope: Single notification per invocation

**Dependencies**
- Inbound: Price Analyzer Sub-Workflow — receives DealInfo when deal detected (P1)
- External: WhatsApp Business API — message delivery service (P0)
- External: n8n Credential Manager — WhatsApp API credentials (P0)

**Contracts**: Service [x] / API [x]

##### Service Interface
```typescript
interface NotificationDeliveryService {
  sendDealAlert(dealInfo: DealInfo): Result<DeliveryConfirmation, DeliveryError>;
}

interface DeliveryConfirmation {
  messageId: string;
  timestamp: string;
  recipient: string;
}

type DeliveryError =
  | { type: "AuthenticationError"; details: string }
  | { type: "RateLimitError"; retryAfter: number }
  | { type: "NetworkError"; details: string };
```

- **Preconditions**: Valid DealInfo input, WhatsApp credentials configured, recipient phone number valid
- **Postconditions**: Message sent (or error logged), delivery confirmation returned
- **Invariants**: Never blocks main workflow on delivery failure, logs full message content on error for manual retry

##### API Contract

**WhatsApp Business API**

| Method | Endpoint | Request | Response | Errors |
|--------|----------|---------|----------|--------|
| POST | `/v1/messages` | `{ to: phone, type: "text", text: { body: message } }` | `{ id: messageId, status: "sent" }` | 401 Unauthorized, 429 Rate Limit, 500 Server Error |

**Message Format Template**:
```
🛫 Flight Deal Alert!

Route: {departureAirport} → {arrivalAirport}
Current Price: R$ {currentPrice}
Average Price: R$ {averagePrice}

💰 Savings: R$ {savingsAmount} ({savingsPercentage}% off)

Dates: {departureDate} - {arrivalDate}

🔗 Book now: https://www.google.com/travel/flights?[query_params]
```

**Implementation Notes**
- **Integration**: n8n WhatsApp node with credential manager authentication
- **Validation**: Phone number format validation before API call
- **Risks**: Rate limits (mitigated by notification queuing if needed), credential expiration (mitigated by error logging and alerting)

---

### Data Persistence Layer

#### Storage Module

| Field | Detail |
|-------|--------|
| Intent | Manage historical price data persistence using JSON file (or SQLite) |
| Requirements | 3, 7 |

**Responsibilities & Constraints**
- Primary responsibility: Read/write/validate historical price data
- Domain boundary: Data persistence only - no business logic
- Transaction scope: Atomic file operations

**Dependencies**
- External: Local Filesystem (Docker volume mount) — data storage (P0)

**Contracts**: Batch [x] / State [x]

##### Batch / Job Contract
- **Trigger**: Called by Price Analyzer for read/write operations
- **Input / validation**: FlightPriceData array (read), single FlightPriceData (write)
- **Output / destination**: JSON file at `/data/flight-prices-history.json`
- **Idempotency & recovery**: Append-only writes; backup file created before writes; corruption recovery via backup restoration

##### State Management
- **State model**: Append-only array of FlightPriceData entries
- **Persistence & consistency**: Atomic file writes via temp file + rename; backup on corruption
- **Concurrency strategy**: Single-writer (n8n workflow concurrency limit prevents concurrent writes)

**Implementation Notes**
- **Integration**: n8n Read/Write Binary Data nodes for file I/O
- **Validation**: Schema validation on read; filter invalid entries
- **Risks**: File growth (monitor size, migrate to SQLite at 10MB threshold); corruption (backup strategy in place)

---

### System Configuration Layer

#### Configuration Module

| Field | Detail |
|-------|--------|
| Intent | Load and validate system configuration parameters |
| Requirements | 8, 7 |

**Responsibilities & Constraints**
- Primary responsibility: Configuration loading, validation, default value handling
- Domain boundary: Configuration management only
- Transaction scope: Per-workflow-execution load

**Dependencies**
- External: n8n Workflow Variables — configuration storage (P0)

**Contracts**: State [x]

##### State Management
- **State model**: Configuration object loaded at workflow start
```typescript
interface SystemConfiguration {
  routes: RouteConfig[];          // Default: [VCP→YVR, GRU→YVR]
  schedule: CronExpression;       // Default: "0 1,4,6,9,12,16,19,22 * * *"
  whatsappRecipient: string;      // Phone number
  timeouts: {
    httpRequest: number;          // Default: 60000ms
    llmExtraction: number;        // Default: 30000ms
  };
  storage: {
    type: "json" | "sqlite";      // Default: "json"
    path: string;                 // Default: "/data/flight-prices-history.json"
  };
}
```

- **Persistence & consistency**: Configuration stored in n8n workflow variables, reloaded on each execution
- **Concurrency strategy**: Read-only during execution

**Implementation Notes**
- **Integration**: n8n Set node for configuration loading
- **Validation**: Default values for missing config; error logging for invalid values
- **Risks**: Configuration tampering (mitigated by n8n access controls)

**Future Enhancement: Credential Security Validation**
- **Requirement**: Req 8 mandates credential scanning to prevent hardcoded secrets in workflow files
- **Implementation Deferred**: Initial deployment accepts manual review; automated validation added in future iteration
- **Planned Approach**:
  - Pre-deployment validation script scanning workflow JSON for patterns: API keys, tokens, passwords
  - Regex patterns for common credential formats (e.g., `sk-[a-zA-Z0-9]+`, `AIza[a-zA-Z0-9]+`)
  - n8n credential reference validation (must use `{{$credentials.name}}` syntax)
  - Git pre-commit hook integration for automatic scanning
- **Risk Mitigation**: Manual code review during implementation phase; documented credential management guidelines in tasks phase

## Data Models

### Domain Model

**Core Aggregates**:

1. **FlightPriceSnapshot** (Entity)
   - Identity: Unique combination of route + timestamp
   - Attributes: departureAirport, arrivalAirport, departureDate, arrivalDate, priceBRL, extractedAt, source
   - Invariants: Price must be positive, dates must be valid ISO format, currency always BRL
   - Business Rules: One snapshot per route per search cycle; duplicates filtered by timestamp uniqueness

2. **RouteAnalytics** (Aggregate Root)
   - Identity: Route (origin-destination pair)
   - Attributes: route identifier, priceHistory (array of FlightPriceSnapshot), averagePrice, lastCalculated
   - Invariants: Minimum 3 snapshots required for average calculation, all snapshots in same currency
   - Business Rules: Average recalculated on each new snapshot; invalid snapshots excluded from calculation

3. **DealAlert** (Value Object)
   - Attributes: route, currentPrice, averagePrice, savingsAmount, savingsPercentage, detectedAt
   - Invariants: savingsAmount = averagePrice - currentPrice, savingsPercentage = (savings / average) * 100
   - Business Rules: Deal detected when currentPrice < averagePrice (strict inequality)

**Domain Events**:
- `PriceSnapshotCollected`: Emitted when new price data successfully extracted and validated
- `DealDetected`: Emitted when price falls below average threshold
- `NotificationSent`: Emitted when WhatsApp message delivered successfully

### Logical Data Model

**Structure Definition**:

**FlightPriceHistory Collection**:
```typescript
interface PriceHistorySchema {
  id: string;                     // UUID
  route: {
    departure: AirportCode;
    arrival: AirportCode;
  };
  priceSnapshot: {
    departureDate: string;        // ISO date
    arrivalDate: string;          // ISO date
    priceBRL: number;
    currency: "BRL";
  };
  metadata: {
    extractedAt: string;          // ISO timestamp
    source: "GoogleFlights";
    llmModel?: string;            // Optional LLM model identifier
  };
}
```

**Referential Integrity**:
- No foreign keys (flat append-only structure)
- Route consistency validated on write (airport codes must match configured routes)

**Temporal Aspects**:
- `extractedAt` timestamp for chronological ordering
- No soft deletes (append-only, indefinite retention per Req 3)

### Physical Data Model

**JSON File Storage** (Initial Implementation):

**File Structure**: `/data/flight-prices-history.json`
```json
{
  "schemaVersion": "1.0",
  "lastUpdated": "2026-04-02T18:35:00Z",
  "routes": {
    "VCP-YVR": [
      {
        "id": "uuid",
        "departureDate": "2026-04-15",
        "arrivalDate": "2026-04-22",
        "priceBRL": 2500,
        "extractedAt": "2026-04-02T18:35:00Z",
        "source": "GoogleFlights"
      }
    ],
    "GRU-YVR": []
  }
}
```

**Performance Optimizations**:
- Grouped by route for efficient per-route queries
- Schema version for migration support
- File size monitoring trigger at 10MB threshold

**SQLite Migration Path** (Future Enhancement):

**Table Definition**:
```sql
CREATE TABLE flight_price_history (
  id TEXT PRIMARY KEY,
  departure_airport TEXT NOT NULL,
  arrival_airport TEXT NOT NULL,
  departure_date TEXT NOT NULL,
  arrival_date TEXT NOT NULL,
  price_brl REAL NOT NULL CHECK(price_brl > 0),
  extracted_at TEXT NOT NULL,
  source TEXT NOT NULL DEFAULT 'GoogleFlights',
  llm_model TEXT,
  UNIQUE(departure_airport, arrival_airport, extracted_at)
);

CREATE INDEX idx_route_timestamp ON flight_price_history(
  departure_airport, arrival_airport, extracted_at DESC
);
```

**Migration Strategy**: Documented script to convert JSON to SQLite when file exceeds 10MB threshold.

## Error Handling

### Error Strategy

**Tiered Error Response**:

1. **Transient Errors** (Network, timeout, rate limits)
   - Strategy: Exponential backoff retry (up to 3 attempts)
   - Example: Google Flights HTTP timeout → Retry after 2s, 4s, 8s
   - Recovery: Log final failure, continue to next route

2. **Data Validation Errors** (Invalid schema, corrupted data)
   - Strategy: Skip invalid entry, log warning, continue processing
   - Example: LLM extraction returns invalid JSON → Log, skip route, continue
   - Recovery: No retry, await next scheduled cycle

3. **Critical System Errors** (Storage failure, configuration missing)
   - Strategy: Log with full context, terminate current cycle gracefully
   - Example: Cannot write to historical data file → Log, exit workflow
   - Recovery: Resume on next scheduled trigger

### Error Categories and Responses

**User Errors (4xx equivalent)**: N/A (no user input in automated workflow)

**System Errors (5xx equivalent)**:
- **Google Flights unreachable (503/timeout)** → Exponential backoff retry (3x), log failure, continue next route
- **LLM API unavailable (500)** → Exponential backoff retry (3x), log failure, skip extraction
- **WhatsApp API failure (500)** → Log with message content, skip notification delivery (non-blocking per Req 7)
- **Storage disk full** → Critical error, log, terminate cycle, alert operator

**Business Logic Errors (422 equivalent)**:
- **Insufficient historical data (<3 points)** → Log info message, skip average calculation and notification
- **Invalid price data (negative/null)** → Log warning, exclude from calculation
- **Below-average detection skip (no average)** → Log info, continue without notification

### Monitoring

**Error Tracking**:
- n8n workflow execution logs for all errors
- Structured error logging with component name, route, timestamp, details
- Critical error threshold: >50% route failures triggers operator alert (Req 7)

**Health Monitoring**:
- Workflow execution success rate metric
- Average execution duration tracking
- Storage file size monitoring (alert at 8MB for migration planning)

## Testing Strategy

### Unit Tests

1. **Average Calculation Logic** (Price Analyzer)
   - Test scenarios: 3 data points, 10 data points, invalid entries mixed with valid
   - Expected behavior: Correct average, invalid entries excluded, <3 points returns error

2. **Below-Average Detection** (Price Analyzer)
   - Test scenarios: price < average, price = average, price > average
   - Expected behavior: Deal flag only when strictly less than average

3. **LLM Extraction Parsing** (Data Collector)
   - Test scenarios: Valid JSON response, malformed JSON, missing fields
   - Expected behavior: Successful parse, validation error on malformed/incomplete data

4. **Configuration Loading with Defaults** (Configuration Module)
   - Test scenarios: Full config, partial config, missing config
   - Expected behavior: Loaded values or defaults applied, validation warnings logged

### Integration Tests

1. **Data Collection → Storage Pipeline** (Data Collector → Price Analyzer → Storage)
   - Test scenario: Simulate HTTP response, LLM extraction, storage write
   - Expected behavior: Price data extracted, validated, stored successfully

2. **Deal Detection → Notification Pipeline** (Price Analyzer → Notification Delivery)
   - Test scenario: Below-average price detected, notification triggered
   - Expected behavior: Deal info prepared, WhatsApp message sent successfully

3. **Error Isolation** (All Workflows)
   - Test scenario: Inject failure in Data Collector for route 1, verify route 2 continues
   - Expected behavior: Route 1 failure logged, route 2 processes successfully

4. **Retry Logic** (Data Collector with transient errors)
   - Test scenario: HTTP timeout on first call, success on second retry
   - Expected behavior: Exponential backoff applied, eventual success logged

### E2E / Workflow Tests

1. **Full Monitoring Cycle** (Main Orchestrator end-to-end)
   - Test scenario: Trigger workflow manually, mock Google Flights and WhatsApp responses
   - Expected behavior: All routes processed, deals detected, notifications sent, execution summary logged

2. **Scheduled Execution** (n8n Cron Trigger)
   - Test scenario: Set test schedule (every minute), verify 3 consecutive executions
   - Expected behavior: Each execution completes independently, no overlap

3. **Configuration Change Hot-Reload** (Configuration Module)
   - Test scenario: Update route configuration mid-cycle, trigger next execution
   - Expected behavior: New configuration loaded without restart

4. **Storage File Corruption Recovery** (Storage Module)
   - Test scenario: Corrupt JSON file, trigger workflow
   - Expected behavior: Backup created, new file initialized, workflow continues

### Performance / Load Tests

1. **LLM Extraction Latency** (Data Collector)
   - Test scenario: Measure extraction time for 10 consecutive calls
   - Expected behavior: Average <5s per call, no degradation

2. **Historical Data Query Performance** (Price Analyzer)
   - Test scenario: Load JSON file with 1000 entries, calculate average
   - Expected behavior: Calculation completes in <1s

3. **Concurrent Route Processing** (Main Orchestrator)
   - Test scenario: Process 2 routes sequentially, measure total execution time
   - Expected behavior: Total time < 120s (within timeout constraints)

## Security Considerations

**Credential Management**:
- WhatsApp API credentials stored exclusively in n8n credential manager (Req 8)
- LLM API keys stored in credential manager, never logged or exposed
- No hardcoded secrets in workflow JSON exports

**Data Protection**:
- Historical price data contains no PII (only flight prices and routes)
- WhatsApp recipient phone number stored as configuration, not logged in error messages
- Local storage only (no external data transmission except APIs)

**Access Control**:
- n8n instance access restricted to localhost (Docker network configuration)
- Workflow JSON exports reviewed for credential leakage before version control commit

**Compliance**:
- No personal data collection (GDPR/LGPD not applicable)
- Flight price data publicly available (no scraping policy violation concerns for personal use)

## Performance & Scalability

**Target Metrics**:
- Workflow execution time: <120s per cycle (within schedule interval)
- Price extraction latency: <10s per route (HTTP + LLM processing)
- Notification delivery: <5s per message
- Historical data query: <1s for average calculation (up to 1000 entries)

**Scaling Approach**:
- **Current design**: Single n8n instance, sequential route processing
- **Horizontal scaling**: Not required (local personal use, fixed route count)
- **Vertical scaling**: Not anticipated (2 routes, 8 executions/day = minimal load)

**Caching Strategy**:
- No caching required (fresh data on every search per requirements)
- Historical data loaded once per execution cycle (acceptable performance)

**Optimization Techniques**:
- Sequential route processing to respect Google Flights rate limits
- LLM extraction prompt optimized for conciseness
- JSON file append-only writes (no full file rewrites)

## Migration Strategy

**Deployment Phases**:

**Phase 1: Initial Deployment**
1. Configure n8n instance with Docker volume mount for `/data`
2. Import workflow JSON files (main + 3 sub-workflows)
3. Configure credentials in n8n credential manager (WhatsApp, LLM API)
4. Set workflow variables (routes, schedule, recipient phone number)
5. Validate configuration and perform manual test execution

**Phase 2: Data Storage Migration (Future)**
1. Monitor JSON file size; trigger migration when approaching 10MB
2. Export JSON data to temporary backup
3. Execute SQLite migration script
4. Update workflow configuration to use SQLite storage type
5. Validate data integrity post-migration

**Rollback Triggers**:
- Critical failures in Phase 1: Revert to pre-deployment state, restore configuration
- Storage migration failure (Phase 2): Restore JSON backup, revert configuration

**Validation Checkpoints**:
- Post-deployment: Manual workflow execution with mock data
- Post-migration: Historical data count verification (JSON vs SQLite)
- Ongoing: Daily execution success rate monitoring
