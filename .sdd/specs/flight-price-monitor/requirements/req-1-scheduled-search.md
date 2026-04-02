# Requirement 1: Scheduled Flight Price Search

**Objective:** As a traveler, I want automated flight price searches executed at regular intervals throughout the day, so that I can track price fluctuations without manual effort.

## Main Flow

**WHEN** scheduled search time is reached (1AM, 4AM, 6AM, 9AM, 12PM, 4PM, 7PM, or 10PM local system time)
**THEN** the Flight Price Monitor SHALL initiate price retrieval for all configured route combinations
**WHERE** routes include VCP→YVR and GRU→YVR

## Alternative Flows

**WHEN** workflow execution is manually triggered by operator
**THEN** the Flight Price Monitor SHALL execute an immediate search cycle outside the regular schedule

## Error Handling

**IF** scheduled search execution fails
**THEN** the Flight Price Monitor SHALL log the error with timestamp and continue with the next scheduled execution without halting the workflow
