# Requirement 8: System Configuration

**Objective:** As a system operator, I want configurable system parameters, so that routes, schedules, and notification settings can be adjusted without code changes.

## Main Flow

**WHEN** Flight Price Monitor workflow is initialized
**THEN** the Flight Price Monitor SHALL load configuration for monitored routes (origin and destination airport codes)
**WHERE** configuration includes VCP→YVR and GRU→YVR as default routes

**WHEN** Flight Price Monitor workflow is initialized
**THEN** the Flight Price Monitor SHALL load configuration for WhatsApp recipient phone number and search schedule execution times
**WHERE** schedule defaults to 8 times daily: 1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, 10PM

## Alternative Flows

**WHEN** configuration changes are made in n8n workflow editor
**THEN** the Flight Price Monitor SHALL apply those changes on the next workflow execution without requiring system restart

## Error Handling

**IF** configuration is missing or invalid
**THEN** the Flight Price Monitor SHALL use default values and log configuration error

**IF** sensitive credentials (API keys, tokens) are found in workflow files
**THEN** the Flight Price Monitor SHALL refuse to execute and log security violation, requiring credentials to be moved to n8n credential manager
