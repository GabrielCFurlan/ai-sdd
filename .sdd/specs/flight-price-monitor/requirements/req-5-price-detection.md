# Requirement 5: Below-Average Price Detection

**Objective:** As a traveler, I want to be alerted when flight prices drop below the historical average, so that I can take advantage of good deals.

## Main Flow

**WHEN** a newly retrieved price is below the calculated historical average for its route
**THEN** the Flight Price Monitor SHALL flag it as a deal
**WHERE** price is considered below-average when strictly less than the calculated average (not equal to)

**WHEN** a below-average price is detected
**THEN** the Flight Price Monitor SHALL prepare notification data including route, current price, historical average, price difference, and percentage savings
**WHERE** each route (VCP-YVR and GRU-YVR) is evaluated independently

## Alternative Flows

**WHEN** multiple prices are retrieved simultaneously for the same route
**THEN** the Flight Price Monitor SHALL evaluate each price independently and prepare separate notifications for each below-average price

## Error Handling

**IF** average calculation is unavailable (insufficient data)
**THEN** the Flight Price Monitor SHALL skip price detection and not trigger notifications for that route
