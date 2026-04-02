# Requirement 4: Price Average Calculation

**Objective:** As a traveler, I want the system to calculate average prices based on historical data, so that below-average prices can be identified as good deals.

## Main Flow

**WHEN** analyzing a newly retrieved price
**THEN** the Flight Price Monitor SHALL calculate the average price for the same route using all historical data
**WHERE** separate averages are computed for each origin-destination pair (VCP-YVR and GRU-YVR) and all prices are in BRL

## Alternative Flows

**WHEN** historical data contains fewer than 3 data points for a route
**THEN** the Flight Price Monitor SHALL skip average calculation and notification for that route, logging insufficient data

## Error Handling

**IF** historical data is corrupted or contains invalid values
**THEN** the Flight Price Monitor SHALL exclude invalid entries from calculation and log data quality issues
