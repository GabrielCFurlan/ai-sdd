# Requirement 2: Web-Based Price Data Collection

**Objective:** As a traveler, I want the system to gather flight prices from Google Flights, so that I receive accurate and current pricing information from a reliable aggregator source.

## Main Flow

**WHEN** price retrieval is initiated for a route
**THEN** the Flight Price Monitor SHALL access Google Flights (https://www.google.com/travel/flights?gl=BR&hl=en)
**WHERE** AI-assisted extraction is used to parse flight prices from Google Flights page structure

**WHEN** accessing Google Flights
**THEN** the Flight Price Monitor SHALL extract departure airport, arrival airport, departure date, arrival date, and price amount
**WHERE** data extraction completes within configured timeout period and currency is always Brazilian Real (BRL)

## Alternative Flows

**WHEN** Google Flights displays multiple price options for the same route (different airlines or times)
**THEN** the Flight Price Monitor SHALL extract the lowest price available for that route

## Error Handling

**IF** Google Flights is unreachable or returns an error
**THEN** the Flight Price Monitor SHALL log the failure with error details and skip the current search cycle

**IF** search cycle exceeds maximum timeout period
**THEN** the Flight Price Monitor SHALL terminate the current search and proceed to next scheduled execution
