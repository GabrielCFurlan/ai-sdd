# Requirements Document

**Version:** 1.1.0
**Last Updated:** 2026-04-01

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-04-01 | Initial requirements specification with 8 requirements in EARS format |
| 1.1.0 | 2026-04-01 | Updated Requirement 2: Specified Google Flights as sole data source, added arrival date extraction, enforced BRL currency |

## Introduction

The Flight Price Monitor is an AI-powered automation agent designed to continuously track flight prices from Brazilian airports (Viracopos - VCP and Guarulhos - GRU) to Vancouver International Airport (YVR) in Canada. The system runs locally on n8n automation platform via Docker, performing scheduled searches throughout the day and notifying the user via WhatsApp when prices drop below historical averages. This enables proactive travel planning by identifying optimal booking opportunities without manual price checking.

## Requirements

### Requirement 1: Scheduled Flight Price Search

**Objective:** As a traveler, I want automated flight price searches executed at regular intervals throughout the day, so that I can track price fluctuations without manual effort.

#### Main Flow

**WHEN** scheduled search time is reached (1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, or 10PM local system time)
**THEN** the Flight Price Monitor SHALL initiate price retrieval for all configured route combinations
**WHERE** routes include VCP→YVR and GRU→YVR

#### Alternative Flows

**WHEN** workflow execution is manually triggered by operator
**THEN** the Flight Price Monitor SHALL execute an immediate search cycle outside the regular schedule

#### Error Handling

**IF** scheduled search execution fails
**THEN** the Flight Price Monitor SHALL log the error with timestamp and continue with the next scheduled execution without halting the workflow

---

### Requirement 2: Web-Based Price Data Collection

**Objective:** As a traveler, I want the system to gather flight prices from Google Flights, so that I receive accurate and current pricing information from a reliable aggregator source.

#### Main Flow

**WHEN** price retrieval is initiated for a route
**THEN** the Flight Price Monitor SHALL access Google Flights (https://www.google.com/travel/flights?gl=BR&hl=en)
**WHERE** AI-assisted extraction is used to parse flight prices from Google Flights page structure

**WHEN** accessing Google Flights
**THEN** the Flight Price Monitor SHALL extract departure airport, arrival airport, departure date, arrival date, and price amount
**WHERE** data extraction completes within configured timeout period and currency is always Brazilian Real (BRL)

#### Alternative Flows

**WHEN** Google Flights displays multiple price options for the same route (different airlines or times)
**THEN** the Flight Price Monitor SHALL extract the lowest price available for that route

#### Error Handling

**IF** Google Flights is unreachable or returns an error
**THEN** the Flight Price Monitor SHALL log the failure with error details and skip the current search cycle

**IF** search cycle exceeds maximum timeout period
**THEN** the Flight Price Monitor SHALL terminate the current search and proceed to next scheduled execution

---

### Requirement 3: Historical Price Data Storage

**Objective:** As a traveler, I want the system to maintain a history of collected flight prices, so that price trends and averages can be calculated for comparison.

#### Main Flow

**WHEN** a flight price is successfully retrieved
**THEN** the Flight Price Monitor SHALL store the price data with timestamp, route information, and source identifier
**WHERE** storage uses local file-based (JSON) or SQLite database

**WHEN** storing price data
**THEN** the Flight Price Monitor SHALL include metadata: search timestamp, departure airport, arrival airport, departure date, arrival date, price (BRL), and data source
**WHERE** historical price data is retained indefinitely for long-term trend analysis

#### Alternative Flows

**WHEN** storage file does not exist
**THEN** the Flight Price Monitor SHALL create new storage file with appropriate schema

**WHEN** storage reaches significant size (>10MB for JSON, >100MB for SQLite)
**THEN** the Flight Price Monitor SHALL log a warning but continue storing data

#### Error Handling

**IF** storage operation fails due to disk write error
**THEN** the Flight Price Monitor SHALL log the error and attempt to continue processing without losing already-collected data from current session

**IF** storage is corrupted or unreadable
**THEN** the Flight Price Monitor SHALL create backup of corrupted file and initialize new storage

---

### Requirement 4: Price Average Calculation

**Objective:** As a traveler, I want the system to calculate average prices based on historical data, so that below-average prices can be identified as good deals.

#### Main Flow

**WHEN** analyzing a newly retrieved price
**THEN** the Flight Price Monitor SHALL calculate the average price for the same route using all historical data
**WHERE** separate averages are computed for each origin-destination pair (VCP-YVR and GRU-YVR) and all prices are in BRL

#### Alternative Flows

**WHEN** historical data contains fewer than 3 data points for a route
**THEN** the Flight Price Monitor SHALL skip average calculation and notification for that route, logging insufficient data

#### Error Handling

**IF** historical data is corrupted or contains invalid values
**THEN** the Flight Price Monitor SHALL exclude invalid entries from calculation and log data quality issues

---

### Requirement 5: Below-Average Price Detection

**Objective:** As a traveler, I want to be alerted when flight prices drop below the historical average, so that I can take advantage of good deals.

#### Main Flow

**WHEN** a newly retrieved price is below the calculated historical average for its route
**THEN** the Flight Price Monitor SHALL flag it as a deal
**WHERE** price is considered below-average when strictly less than the calculated average (not equal to)

**WHEN** a below-average price is detected
**THEN** the Flight Price Monitor SHALL prepare notification data including route, current price, historical average, price difference, and percentage savings
**WHERE** each route (VCP-YVR and GRU-YVR) is evaluated independently

#### Alternative Flows

**WHEN** multiple prices are retrieved simultaneously for the same route
**THEN** the Flight Price Monitor SHALL evaluate each price independently and prepare separate notifications for each below-average price

#### Error Handling

**IF** average calculation is unavailable (insufficient data)
**THEN** the Flight Price Monitor SHALL skip price detection and not trigger notifications for that route

---

### Requirement 6: WhatsApp Notification Delivery

**Objective:** As a traveler, I want to receive instant WhatsApp messages when good flight deals are found, so that I can act quickly on price opportunities.

#### Main Flow

**WHEN** a below-average price is detected
**THEN** the Flight Price Monitor SHALL send a WhatsApp message to the configured recipient phone number
**WHERE** message includes departure airport, arrival airport, current price, historical average price, amount saved, and percentage discount

**WHEN** formatting the WhatsApp message
**THEN** the Flight Price Monitor SHALL use clear, readable format with appropriate labels and emoji indicators
**WHERE** authentication uses credentials stored securely in n8n credential manager

#### Alternative Flows

**WHEN** multiple deals are detected in single search cycle
**THEN** the Flight Price Monitor SHALL send individual WhatsApp messages for each deal rather than combining into single message

#### Error Handling

**IF** WhatsApp message delivery fails due to API error
**THEN** the Flight Price Monitor SHALL log the error with full message content and continue monitoring without blocking subsequent operations

**IF** WhatsApp API credentials are invalid or expired
**THEN** the Flight Price Monitor SHALL log authentication failure and skip notification delivery until credentials are updated

---

### Requirement 7: Error Handling and Resilience

**Objective:** As a system operator, I want the monitoring system to handle failures gracefully and continue operating, so that temporary issues do not disrupt the service.

#### Main Flow

**WHEN** any individual component fails (web scraping, storage, notification)
**THEN** the Flight Price Monitor SHALL log detailed error information with timestamp, component name, and error details
**WHERE** remaining operations continue executing

**WHEN** processing multiple data sources
**THEN** the Flight Price Monitor SHALL isolate failures to individual sources
**WHERE** failure of one source does not prevent processing of remaining sources

#### Alternative Flows

**WHEN** transient network errors occur
**THEN** the Flight Price Monitor SHALL implement retry logic with exponential backoff (up to 3 attempts)

#### Error Handling

**IF** a critical error occurs that prevents workflow continuation
**THEN** the Flight Price Monitor SHALL log the error with full context for debugging and terminate current execution cycle gracefully

**IF** error rate exceeds threshold (>50% of operations failing)
**THEN** the Flight Price Monitor SHALL log critical alert and continue attempting operations

---

### Requirement 8: System Configuration

**Objective:** As a system operator, I want configurable system parameters, so that routes, schedules, and notification settings can be adjusted without code changes.

#### Main Flow

**WHEN** Flight Price Monitor workflow is initialized
**THEN** the Flight Price Monitor SHALL load configuration for monitored routes (origin and destination airport codes)
**WHERE** configuration includes VCP→YVR and GRU→YVR as default routes

**WHEN** Flight Price Monitor workflow is initialized
**THEN** the Flight Price Monitor SHALL load configuration for WhatsApp recipient phone number and search schedule execution times
**WHERE** schedule defaults to 8 times daily: 1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, 10PM

#### Alternative Flows

**WHEN** configuration changes are made in n8n workflow editor
**THEN** the Flight Price Monitor SHALL apply those changes on the next workflow execution without requiring system restart

#### Error Handling

**IF** configuration is missing or invalid
**THEN** the Flight Price Monitor SHALL use default values and log configuration error

**IF** sensitive credentials (API keys, tokens) are found in workflow files
**THEN** the Flight Price Monitor SHALL refuse to execute and log security violation, requiring credentials to be moved to n8n credential manager
