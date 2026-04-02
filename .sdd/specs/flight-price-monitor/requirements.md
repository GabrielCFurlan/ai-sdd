# Requirements Document

**Version:** 1.2.0
**Last Updated:** 2026-04-01

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-04-01 | Initial requirements specification with 8 requirements in EARS format |
| 1.1.0 | 2026-04-01 | Updated Requirement 2: Specified Google Flights as sole data source, added arrival date extraction, enforced BRL currency |
| 1.2.0 | 2026-04-01 | Restructured requirements into individual files for better modularity and maintainability |

## Introduction

The Flight Price Monitor is an AI-powered automation agent designed to continuously track flight prices from Brazilian airports (Viracopos - VCP and Guarulhos - GRU) to Vancouver International Airport (YVR) in Canada. The system runs locally on n8n automation platform via Docker, performing scheduled searches throughout the day and notifying the user via WhatsApp when prices drop below historical averages. This enables proactive travel planning by identifying optimal booking opportunities without manual price checking.

## Requirements Index

This specification contains **8 functional requirements** organized into individual documents:

### [Requirement 1: Scheduled Flight Price Search](./requirements/req-1-scheduled-search.md)
Automated flight price searches executed 8 times daily at predetermined intervals.

**Key Points:**
- Scheduled executions: 1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, 10PM
- Routes: VCP→YVR and GRU→YVR
- Manual trigger support

---

### [Requirement 2: Web-Based Price Data Collection](./requirements/req-2-data-collection.md)
Data extraction from Google Flights using AI-assisted parsing.

**Key Points:**
- Source: Google Flights (https://www.google.com/travel/flights?gl=BR&hl=en)
- Extracted data: departure/arrival airports, dates, price (BRL)
- Lowest price selection when multiple options available

---

### [Requirement 3: Historical Price Data Storage](./requirements/req-3-historical-storage.md)
Persistent storage of flight price history for trend analysis.

**Key Points:**
- Storage format: JSON or SQLite (local)
- Metadata: timestamps, route info, prices, data source
- Indefinite retention for long-term analysis

---

### [Requirement 4: Price Average Calculation](./requirements/req-4-average-calculation.md)
Average price computation per route using historical data.

**Key Points:**
- Separate averages for VCP-YVR and GRU-YVR
- Minimum 3 data points required
- All prices in BRL (no conversion needed)

---

### [Requirement 5: Below-Average Price Detection](./requirements/req-5-price-detection.md)
Identification of flight prices below historical average.

**Key Points:**
- Deal flagging when price < average
- Independent evaluation per route
- Notification data preparation (savings, percentage)

---

### [Requirement 6: WhatsApp Notification Delivery](./requirements/req-6-whatsapp-notification.md)
Instant mobile alerts for detected flight deals.

**Key Points:**
- WhatsApp message delivery to configured recipient
- Message content: route, prices, savings, percentage
- Individual messages per deal

---

### [Requirement 7: Error Handling and Resilience](./requirements/req-7-error-handling.md)
Graceful failure handling and continuous operation.

**Key Points:**
- Detailed error logging with context
- Isolated component failures
- Retry logic for transient errors (exponential backoff)

---

### [Requirement 8: System Configuration](./requirements/req-8-configuration.md)
Configurable parameters without code changes.

**Key Points:**
- Routes, schedules, notification settings
- Credentials in n8n credential manager only
- Dynamic configuration updates

---

## Requirements Coverage Summary

| Category | Requirements | Status |
|----------|-------------|--------|
| **Core Functionality** | Req 1, 2, 3 | ✅ Specified |
| **Price Intelligence** | Req 4, 5 | ✅ Specified |
| **Notifications** | Req 6 | ✅ Specified |
| **System Quality** | Req 7, 8 | ✅ Specified |

## Template Standard

All requirements follow the **EARS format** with structured sections:
- **Main Flow**: WHEN/THEN/WHERE statements
- **Alternative Flows**: Edge case scenarios
- **Error Handling**: IF/THEN failure responses

This format ensures testability, clarity, and traceability throughout design and implementation phases.
