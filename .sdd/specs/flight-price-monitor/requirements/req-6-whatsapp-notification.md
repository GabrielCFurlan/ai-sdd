# Requirement 6: WhatsApp Notification Delivery

**Objective:** As a traveler, I want to receive instant WhatsApp messages when good flight deals are found, so that I can act quickly on price opportunities.

## Main Flow

**WHEN** a below-average price is detected
**THEN** the Flight Price Monitor SHALL send a WhatsApp message to the configured recipient phone number
**WHERE** message includes departure airport, arrival airport, current price, historical average price, amount saved, and percentage discount

**WHEN** formatting the WhatsApp message
**THEN** the Flight Price Monitor SHALL use clear, readable format with appropriate labels and emoji indicators
**WHERE** authentication uses credentials stored securely in n8n credential manager

## Alternative Flows

**WHEN** multiple deals are detected in single search cycle
**THEN** the Flight Price Monitor SHALL send individual WhatsApp messages for each deal rather than combining into single message

## Error Handling

**IF** WhatsApp message delivery fails due to API error
**THEN** the Flight Price Monitor SHALL log the error with full message content and continue monitoring without blocking subsequent operations

**IF** WhatsApp API credentials are invalid or expired
**THEN** the Flight Price Monitor SHALL log authentication failure and skip notification delivery until credentials are updated
