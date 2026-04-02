# Requirement 3: Historical Price Data Storage

**Objective:** As a traveler, I want the system to maintain a history of collected flight prices, so that price trends and averages can be calculated for comparison.

## Main Flow

**WHEN** a flight price is successfully retrieved
**THEN** the Flight Price Monitor SHALL store the price data with timestamp, route information, and source identifier
**WHERE** storage uses local file-based (JSON) or SQLite database

**WHEN** storing price data
**THEN** the Flight Price Monitor SHALL include metadata: search timestamp, departure airport, arrival airport, departure date, arrival date, price (BRL), and data source
**WHERE** historical price data is retained indefinitely for long-term trend analysis

## Alternative Flows

**WHEN** storage file does not exist
**THEN** the Flight Price Monitor SHALL create new storage file with appropriate schema

**WHEN** storage reaches significant size (>10MB for JSON, >100MB for SQLite)
**THEN** the Flight Price Monitor SHALL log a warning but continue storing data

## Error Handling

**IF** storage operation fails due to disk write error
**THEN** the Flight Price Monitor SHALL log the error and attempt to continue processing without losing already-collected data from current session

**IF** storage is corrupted or unreadable
**THEN** the Flight Price Monitor SHALL create backup of corrupted file and initialize new storage
