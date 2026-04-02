# Implementation Tasks

## Overview

This document outlines the implementation tasks for the Flight Price Monitor feature. Tasks are organized to enable incremental development with clear progression from foundational workflows to full system integration.

**Total Effort Estimate**: 15-20 hours across 4 major workflows and system integration.

---

## Task List

### 1. Environment Setup and Configuration

- [ ] 1.1 (P) Configure n8n Docker environment and credentials
  - Mount Docker volume at `/data` for persistent storage
  - Create n8n credentials for Gemini API (API key from Google AI Studio)
  - Create n8n credentials for WhatsApp Business API
  - Verify n8n instance accessible and credentials stored securely
  - _Requirements: 8_

- [ ] 1.2 (P) Initialize data storage structure
  - Create `/data/flight-prices-history.json` with initial schema (routes object with VCP-YVR and GRU-YVR arrays)
  - Validate JSON file structure with sample entry
  - Configure file permissions for n8n read/write access
  - _Requirements: 3_

---

### 2. Data Collector Sub-Workflow

- [ ] 2.1 Build Google Flights scraping workflow
  - Create `data-collector.json` workflow with Execute Workflow Trigger accepting `departure` and `arrival` parameters
  - Add Set node to construct Google Flights URL with route parameters (gl=BR, hl=en, tfs query string)
  - Add HTTP Request node to fetch Google Flights HTML with 60-second timeout and retry logic (3 attempts, exponential backoff)
  - Configure user-agent header and request throttling to avoid anti-scraping measures
  - _Requirements: 2, 7_

- [ ] 2.2 Integrate Gemini API for price extraction
  - Add HTTP Request node for Gemini API (generativelanguage.googleapis.com/v1/models/gemini-pro:generateContent)
  - Configure authentication using n8n credential manager reference
  - Build extraction prompt with structured JSON schema (departureAirport, arrivalAirport, departureDate, arrivalDate, priceBRL, currency)
  - Include prompt rules: lowest price selection, BRL currency enforcement, null handling for invalid data
  - Add retry logic for Gemini API failures (3 attempts)
  - _Requirements: 2, 7_

- [ ] 2.3 Validate extracted flight data
  - Add Function node to parse Gemini response and extract JSON from candidates array
  - Implement schema validation (all required fields present, correct types)
  - Implement business rule validation: price range 500-15000 BRL, arrivalDate > departureDate, airport codes match input, currency equals "BRL"
  - Add error handling for validation failures with detailed logging
  - Add Respond to Workflow node returning validated FlightPriceData or error
  - _Requirements: 2, 7_

---

### 3. Price Analyzer Sub-Workflow

- [ ] 3.1 Build price storage and retrieval logic
  - Create `price-analyzer.json` workflow with Execute Workflow Trigger accepting `priceData` parameter
  - Add Read Binary File node for `/data/flight-prices-history.json` with continue-on-fail enabled
  - Add Function node to parse JSON and handle missing file scenario (initialize empty structure)
  - Implement route-specific filtering logic (e.g., "VCP-YVR" key lookup)
  - _Requirements: 3, 7_

- [ ] 3.2 Implement average price calculation
  - Add Function node to calculate average from historical route prices
  - Filter invalid entries (null prices, missing fields, negative values) before calculation
  - Check minimum data point requirement (3 entries) and skip calculation if insufficient
  - Compute arithmetic mean of valid prices in BRL
  - Return average price or null with insufficientData flag
  - _Requirements: 4_

- [ ] 3.3 Build deal detection logic
  - Add Function node to compare current price against calculated average
  - Implement strict inequality check (currentPrice < averagePrice)
  - Prepare DealInfo object with route, currentPrice, averagePrice, savingsAmount, savingsPercentage
  - Calculate savings: savingsAmount = averagePrice - currentPrice, savingsPercentage = (savings / average) × 100
  - Set dealDetected boolean flag for branching logic
  - _Requirements: 5_

- [ ] 3.4 Persist new price data to storage
  - Add Function node to append new price entry to historical data JSON structure
  - Generate unique ID (UUID) for each entry
  - Add metadata: extractedAt timestamp, source ("GoogleFlights"), route information
  - Add Write Binary File node to save updated JSON to `/data/flight-prices-history.json`
  - Implement atomic write pattern (write to temp file, then rename) for data integrity
  - Add error handling for disk write failures with logging
  - _Requirements: 3, 7_

- [ ] 3.5 Add conditional branching for deal notification
  - Add IF node checking `dealDetected === true` condition
  - Configure true branch to Execute Workflow (notification-delivery)
  - Configure both branches to proceed to storage append task
  - Pass DealInfo object to notification workflow when deal detected
  - _Requirements: 5, 6_

---

### 4. Notification Delivery Sub-Workflow

- [ ] 4.1 (P) Build WhatsApp notification workflow
  - Create `notification-delivery.json` workflow with Execute Workflow Trigger accepting `dealInfo` parameter
  - Add Function node to format message template with route, prices, savings, percentage, and dates
  - Include emoji indicators (🛫 for deal alert, 💰 for savings)
  - Format currency values with proper thousands separators and R$ symbol
  - _Requirements: 6_

- [ ] 4.2 (P) Integrate WhatsApp Business API
  - Add WhatsApp node (or HTTP Request node for WhatsApp Business API endpoint)
  - Configure authentication using n8n credential manager reference
  - Set recipient phone number from workflow parameter
  - Set message body from formatted template
  - Add retry logic (2 attempts) for transient delivery failures
  - Add error handling to log failures without blocking workflow (continue-on-fail enabled)
  - _Requirements: 6, 7_

---

### 5. Main Orchestrator Workflow

- [ ] 5.1 Build main workflow with schedule trigger
  - Create `main-orchestrator.json` workflow with Cron Trigger node
  - Configure cron expression: `0 1,4,6,9,12,16,19,22 * * *` (8 daily executions)
  - Set timezone to America/Sao_Paulo
  - Add manual trigger option for operator-initiated searches
  - _Requirements: 1, 8_

- [ ] 5.2 Configure routes and system parameters
  - Add Set node to define routes array: [{departure: "VCP", arrival: "YVR"}, {departure: "GRU", arrival: "YVR"}]
  - Add WhatsApp recipient phone number configuration
  - Add timeout configurations (httpRequest: 60000ms, llmExtraction: 30000ms)
  - Implement default value loading for missing configuration parameters
  - _Requirements: 8_

- [ ] 5.3 Implement route iteration and sub-workflow orchestration
  - Add Loop Over Items node (splitInBatches) with batch size 1 for sequential route processing
  - Add Execute Workflow node for data-collector with route parameters (departure, arrival)
  - Configure "wait for completion" and "continue on fail" settings for isolated error handling
  - Add Execute Workflow node for price-analyzer with collected price data
  - Ensure failures in one route do not block processing of remaining routes
  - _Requirements: 1, 7_

- [ ] 5.4 Add execution logging and monitoring
  - Add Function node to aggregate execution results (routes processed, routes failed, deals detected)
  - Log execution summary with timestamp and status
  - Track error counts per component (collector, analyzer, notifier)
  - Log critical alert if error rate exceeds 50% threshold
  - _Requirements: 7_

---

### 6. System Integration and Testing

- [ ] 6.1 End-to-end workflow integration testing
  - Import all 4 workflow files into n8n instance
  - Verify workflow linkages (Execute Workflow nodes reference correct workflow IDs)
  - Perform manual trigger test with mock Google Flights response
  - Validate data flow: scraping → extraction → validation → storage → analysis → notification
  - Verify error isolation: inject failure in one route, confirm other route continues
  - _Requirements: 1, 2, 3, 4, 5, 6, 7_

- [ ] 6.2 Test scheduled execution and concurrency
  - Configure test cron schedule (e.g., every 5 minutes)
  - Verify 3 consecutive executions complete successfully
  - Confirm no workflow overlap (concurrency limit enforced)
  - Validate configuration hot-reload: update routes in Set node, trigger execution, confirm new routes processed
  - _Requirements: 1, 8_

- [ ] 6.3 Validate storage and data persistence
  - Execute workflow multiple times to accumulate historical data
  - Verify JSON file structure maintained after multiple writes
  - Test storage file corruption recovery: corrupt JSON file manually, trigger workflow, confirm backup created and new file initialized
  - Validate average calculation with 2 entries (insufficient data), then 3+ entries (calculation proceeds)
  - _Requirements: 3, 4_

- [ ] 6.4 Test notification delivery and error handling
  - Verify WhatsApp message format matches template specification
  - Test deal detection with manually inserted below-average price in historical data
  - Test WhatsApp API failure scenario (invalid credentials): confirm error logged, workflow continues
  - Validate retry logic for transient errors (HTTP timeout, Gemini API 500 error)
  - _Requirements: 6, 7_

---

## Requirements Coverage Verification

| Requirement | Covered by Tasks | Status |
|-------------|-----------------|--------|
| 1 - Scheduled Search | 5.1, 5.3, 6.1, 6.2 | ✅ Complete |
| 2 - Data Collection | 2.1, 2.2, 2.3, 6.1 | ✅ Complete |
| 3 - Historical Storage | 1.2, 3.1, 3.4, 6.3 | ✅ Complete |
| 4 - Average Calculation | 3.2, 6.3 | ✅ Complete |
| 5 - Price Detection | 3.3, 3.5, 6.4 | ✅ Complete |
| 6 - WhatsApp Notification | 3.5, 4.1, 4.2, 6.4 | ✅ Complete |
| 7 - Error Handling | 2.1, 2.2, 2.3, 3.1, 3.4, 4.2, 5.3, 5.4, 6.1, 6.4 | ✅ Complete |
| 8 - Configuration | 1.1, 5.1, 5.2, 6.2 | ✅ Complete |

---

## Implementation Notes

### Parallel Execution

Tasks marked with `(P)` can be executed in parallel as they have no dependencies on each other:
- **1.1 and 1.2**: Environment setup and data initialization are independent
- **4.1 and 4.2**: Notification workflow development is independent from data collection/analysis workflows

### Task Dependencies

**Sequential Dependencies**:
- Task 2 (Data Collector) must complete before Task 3 (Price Analyzer) as analyzer depends on collector's output structure
- Task 3 must complete before Task 4 (Notification Delivery) as notifier receives deal data from analyzer
- Tasks 1-4 must complete before Task 5 (Main Orchestrator) as orchestrator invokes all sub-workflows
- Task 5 must complete before Task 6 (Integration Testing) as testing validates the complete system

### Testing Strategy

All testing tasks (6.1-6.4) validate acceptance criteria from requirements and should be executed after core implementation completes. These are integration-level tests performed directly in n8n using manual triggers and execution logs.

---

## Next Steps

After task approval:
1. Clear conversation context for optimal implementation performance
2. Execute tasks sequentially starting with Task 1.1
3. Use `/sdd:spec-impl flight-price-monitor 1.1` to begin implementation
4. Mark tasks complete as they finish in n8n workflow exports
