# Flight Price Monitor - Testing Guide

This document provides step-by-step testing instructions for all implementation tasks (6.1-6.4).

## Prerequisites

Before testing, ensure:
- ✅ Docker container running (`docker-compose ps`)
- ✅ All 4 workflows imported into n8n
- ✅ Gemini API credential configured
- ✅ WhatsApp API credential configured (or alternative notification method)
- ✅ Data directory accessible at `/data`

## Task 6.1: End-to-End Workflow Integration Testing

### Test 1: Import All Workflows

**Steps**:
1. Open n8n UI at http://localhost:5678
2. Navigate to **Workflows**
3. Click **Import from File**
4. Import each workflow file:
   - `workflows/data-collector.json`
   - `workflows/price-analyzer.json`
   - `workflows/notification-delivery.json`
   - `workflows/main-orchestrator.json`
5. Verify all workflows appear in the workflow list

**Expected Result**: All 4 workflows visible in n8n UI with no import errors.

---

### Test 2: Verify Workflow Linkages

**Steps**:
1. Open **Main Orchestrator** workflow
2. Inspect the "Execute Data Collector" node
3. Verify it references the correct Data Collector workflow ID
4. Repeat for "Execute Price Analyzer" node
5. Open **Price Analyzer** workflow
6. Verify "Execute Notification Workflow" node references Notification Delivery workflow

**Expected Result**: All Execute Workflow nodes have valid workflow ID references (not broken).

**Fix if broken**:
- Click on Execute Workflow node
- Select correct workflow from dropdown
- Save workflow

---

### Test 3: Manual Trigger Test with Mock Data

**Objective**: Test Data Collector workflow independently with mock Google Flights response.

**Steps**:
1. Open **Data Collector** workflow
2. Click on "Execute Workflow Trigger" node
3. Click **"Execute Node"** (test mode)
4. Provide test input:
   ```json
   {
     "departure": "VCP",
     "arrival": "YVR"
   }
   ```
5. Execute and observe each node:
   - Build Google Flights URL: Should construct valid URL
   - Fetch Google Flights HTML: May fail (expected - Google anti-scraping) or return HTML
   - Call Gemini API: Check if API key is working
   - Parse Gemini Response: Verify JSON extraction
   - Validate Extracted Data: Check validation rules applied

**Expected Result**:
- If Gemini extraction succeeds: Valid FlightPriceData returned
- If Google Flights blocks: Error logged, workflow continues gracefully

**Common Issues**:
- **Gemini API 401 Error**: Check API key in credentials
- **Google Flights timeout**: Expected for automated scraping - add request throttling
- **Validation errors**: Check Gemini response format

---

### Test 4: Data Flow Validation

**Steps**:
1. Open **Main Orchestrator** workflow
2. Click **Manual Trigger** to start execution
3. Monitor execution in real-time (n8n execution view)
4. Verify data flows through:
   - Config loaded → Routes split → Data Collector invoked → Price Analyzer invoked → Results tracked
5. Check console logs for execution summary

**Expected Result**:
- Both routes (VCP-YVR, GRU-YVR) processed
- Price data extracted and validated
- Historical file updated
- Execution summary logged

---

### Test 5: Error Isolation

**Objective**: Verify that one route failure doesn't block other routes.

**Steps**:
1. Temporarily modify **Data Collector** workflow:
   - Add a Code node that throws error if departure === "VCP"
2. Execute **Main Orchestrator** manually
3. Observe that:
   - VCP-YVR route fails
   - GRU-YVR route continues and completes successfully
4. Check execution logs for error handling

**Expected Result**:
- VCP-YVR shows error in summary
- GRU-YVR processes normally
- Error rate calculated correctly

---

## Task 6.2: Test Scheduled Execution and Concurrency

### Test 6: Modify Schedule for Testing

**Steps**:
1. Open **Main Orchestrator** workflow
2. Locate "Schedule Trigger (8x Daily)" node
3. Temporarily change cron expression to: `*/5 * * * *` (every 5 minutes)
4. Save workflow
5. Activate workflow (toggle switch at top-right)
6. Wait 15 minutes
7. Check **Executions** tab - should show 3 completed executions

**Expected Result**:
- 3 executions visible in executions list
- Each execution shows similar structure
- No overlap between executions

---

### Test 7: Verify No Workflow Overlap

**Steps**:
1. Check execution start/end timestamps in n8n UI
2. Calculate duration of each execution
3. Verify next execution starts AFTER previous completes
4. Check for any "Execution already running" warnings

**Expected Result**: Sequential execution, no concurrency conflicts.

**n8n Concurrency Settings** (if needed):
- Workflow Settings → Execution → "Limit execution to 1 at a time"

---

### Test 8: Configuration Hot-Reload

**Steps**:
1. Open **Main Orchestrator** workflow
2. Locate "Load System Configuration" node
3. Modify routes array - add test route:
   ```javascript
   [
     { departure: 'VCP', arrival: 'YVR' },
     { departure: 'GRU', arrival: 'YVR' },
     { departure: 'TEST', arrival: 'YVR' }
   ]
   ```
4. Save workflow (do NOT restart n8n container)
5. Execute manually
6. Verify 3 routes processed in execution summary

**Expected Result**: Configuration changes applied without restart.

**Restore Original**:
- Remove TEST route after testing
- Save workflow

---

## Task 6.3: Validate Storage and Data Persistence

### Test 9: Accumulate Historical Data

**Steps**:
1. Check initial data file:
   ```bash
   cat data/flight-prices-history.json | jq .
   ```
2. Execute Main Orchestrator manually 3 times
3. After each execution, check file:
   ```bash
   cat data/flight-prices-history.json | jq '.routes["VCP-YVR"] | length'
   cat data/flight-prices-history.json | jq '.routes["GRU-YVR"] | length'
   ```
4. Verify entry count increases after each execution

**Expected Result**:
- VCP-YVR array has 3 entries
- GRU-YVR array has 3 entries
- Each entry has: id, departureDate, arrivalDate, priceBRL, extractedAt, source

---

### Test 10: JSON Structure Validation

**Steps**:
1. Validate JSON structure:
   ```bash
   cat data/flight-prices-history.json | jq . > /dev/null && echo "Valid JSON" || echo "Invalid JSON"
   ```
2. Check schema version:
   ```bash
   cat data/flight-prices-history.json | jq -r '.schemaVersion'
   ```
3. Check lastUpdated timestamp:
   ```bash
   cat data/flight-prices-history.json | jq -r '.lastUpdated'
   ```

**Expected Result**:
- Valid JSON format
- schemaVersion: "1.0"
- lastUpdated reflects recent execution

---

### Test 11: Corruption Recovery

**Steps**:
1. Backup current data:
   ```bash
   cp data/flight-prices-history.json data/flight-prices-history.json.backup
   ```
2. Corrupt the JSON file:
   ```bash
   echo "{invalid json" > data/flight-prices-history.json
   ```
3. Execute Main Orchestrator manually
4. Check workflow handles corruption:
   - Check console logs for corruption detection
   - Verify new file initialized

**Expected Result**:
- Workflow detects corruption
- Fresh file created with empty routes
- Execution continues successfully

**Restore Backup**:
```bash
cp data/flight-prices-history.json.backup data/flight-prices-history.json
```

---

### Test 12: Average Calculation with Insufficient Data

**Steps**:
1. Reset data file to have only 2 entries for VCP-YVR:
   ```bash
   cat > data/flight-prices-history.json <<'EOF'
   {
     "schemaVersion": "1.0",
     "lastUpdated": "2026-04-02T19:45:00Z",
     "routes": {
       "VCP-YVR": [
         {
           "id": "test-1",
           "departureDate": "2026-04-15",
           "arrivalDate": "2026-04-22",
           "priceBRL": 2500,
           "extractedAt": "2026-04-02T19:00:00Z",
           "source": "GoogleFlights"
         },
         {
           "id": "test-2",
           "departureDate": "2026-04-16",
           "arrivalDate": "2026-04-23",
           "priceBRL": 2600,
           "extractedAt": "2026-04-02T19:05:00Z",
           "source": "GoogleFlights"
         }
       ],
       "GRU-YVR": []
     }
   }
   EOF
   ```
2. Execute Main Orchestrator
3. Check execution logs for "Insufficient data" message
4. Verify no notification sent

**Expected Result**:
- Average calculation skipped
- Log shows "Insufficient data: 2 points (minimum 3 required)"
- No deal detection or notification

---

### Test 13: Average Calculation with Sufficient Data

**Steps**:
1. Add a 3rd entry manually or execute workflow again
2. File should now have 3+ entries for VCP-YVR
3. Execute Main Orchestrator
4. Check logs for average calculation:
   - "Average calculated for VCP-YVR: R$ XXXX.XX (3 data points)"

**Expected Result**: Average computed successfully, comparison performed.

---

## Task 6.4: Test Notification Delivery and Error Handling

### Test 14: WhatsApp Message Format

**Steps**:
1. Open **Notification Delivery** workflow
2. Manually execute with test deal data:
   ```json
   {
     "dealInfo": {
       "route": "VCP-YVR",
       "departureAirport": "VCP",
       "arrivalAirport": "YVR",
       "currentPrice": 2200,
       "averagePrice": 2800,
       "savingsAmount": 600,
       "savingsPercentage": 21,
       "departureDate": "2026-04-15",
       "arrivalDate": "2026-04-22"
     }
   }
   ```
3. Check formatted message output in "Format WhatsApp Message" node

**Expected Message Format**:
```
🛫 Flight Deal Alert!

Route: VCP → YVR
Current Price: R$ 2.200,00
Average Price: R$ 2.800,00

💰 Savings: R$ 600,00 (21% off)

Dates: 2026-04-15 - 2026-04-22

🔗 Search on Google Flights:
https://www.google.com/travel/flights?gl=BR&hl=en

⏰ Alert sent at [timestamp]
```

**Expected Result**: Message formatted correctly with emojis and currency values.

---

### Test 15: Deal Detection with Below-Average Price

**Steps**:
1. Manually insert a below-average price in history:
   ```bash
   # Add a 4th entry with low price
   cat > data/test-low-price.json <<'EOF'
   {
     "id": "test-low",
     "departureDate": "2026-04-17",
     "arrivalDate": "2026-04-24",
     "priceBRL": 2000,
     "extractedAt": "2026-04-02T20:00:00Z",
     "source": "GoogleFlights"
   }
   EOF
   ```
2. Open Price Analyzer workflow in n8n
3. Test manually with this low price
4. Verify deal detection triggers
5. Check notification workflow invoked

**Expected Result**:
- Deal detected: `currentPrice (2000) < averagePrice (2500)`
- Notification workflow executed
- WhatsApp message sent

---

### Test 16: WhatsApp API Failure Handling

**Steps**:
1. Temporarily break WhatsApp credential:
   - Go to Credentials → WhatsApp API
   - Change access token to invalid value
2. Execute notification workflow with test deal
3. Check error handling:
   - Error logged in "Log Delivery Result" node
   - Workflow continues (doesn't crash)
   - Message content logged for manual retry

**Expected Result**:
- ❌ WhatsApp delivery failed logged
- Message content preserved in logs
- Workflow completes gracefully

**Restore Credential**:
- Fix WhatsApp access token in credentials

---

### Test 17: Retry Logic for Transient Errors

**Steps**:
1. Check retry settings in workflows:
   - Data Collector → Fetch Google Flights HTML: 3 retries
   - Data Collector → Call Gemini API: 3 retries
   - Notification Delivery → Send WhatsApp: 2 retries
2. Simulate transient error (temporary network issue):
   - Disconnect network briefly during execution
3. Observe retry attempts in execution logs

**Expected Result**:
- Workflow retries automatically
- Exponential backoff applied (2s, 4s intervals)
- Success after retry or final failure logged

---

## Test Results Summary

After completing all tests, document results:

| Test # | Test Name | Status | Notes |
|--------|-----------|--------|-------|
| 1 | Import workflows | ⬜ Pass / ⬜ Fail | |
| 2 | Verify linkages | ⬜ Pass / ⬜ Fail | |
| 3 | Manual trigger test | ⬜ Pass / ⬜ Fail | |
| 4 | Data flow validation | ⬜ Pass / ⬜ Fail | |
| 5 | Error isolation | ⬜ Pass / ⬜ Fail | |
| 6 | Schedule modification | ⬜ Pass / ⬜ Fail | |
| 7 | No overlap | ⬜ Pass / ⬜ Fail | |
| 8 | Config hot-reload | ⬜ Pass / ⬜ Fail | |
| 9 | Accumulate data | ⬜ Pass / ⬜ Fail | |
| 10 | JSON structure | ⬜ Pass / ⬜ Fail | |
| 11 | Corruption recovery | ⬜ Pass / ⬜ Fail | |
| 12 | Insufficient data | ⬜ Pass / ⬜ Fail | |
| 13 | Sufficient data | ⬜ Pass / ⬜ Fail | |
| 14 | Message format | ⬜ Pass / ⬜ Fail | |
| 15 | Deal detection | ⬜ Pass / ⬜ Fail | |
| 16 | WhatsApp failure | ⬜ Pass / ⬜ Fail | |
| 17 | Retry logic | ⬜ Pass / ⬜ Fail | |

## Common Issues and Solutions

### Issue: Gemini API 401 Unauthorized
**Solution**:
- Verify API key in n8n Credentials
- Test key manually: `curl "https://generativelanguage.googleapis.com/v1/models?key=YOUR_KEY"`
- Generate new key at https://ai.google.dev/

### Issue: Google Flights blocks requests
**Solution**:
- Expected behavior for automated scraping
- Add request throttling (delay between routes)
- Use rotating user agents
- Consider alternative flight price APIs

### Issue: WhatsApp message not delivered
**Solution**:
- Check WhatsApp Business API credentials
- Verify recipient phone number format (+country code)
- Check API rate limits
- Test with alternative notification (email, Slack, webhook)

### Issue: File permissions error on `/data`
**Solution**:
```bash
sudo chown -R $USER:$USER data/
chmod 755 data/
chmod 644 data/flight-prices-history.json
```

### Issue: Workflow not found in Execute Workflow node
**Solution**:
- Import all workflows first
- Refresh workflow list in node settings
- Select workflow from dropdown (not by name, by ID)

## Next Steps After Testing

Once all tests pass:

1. **Restore Production Schedule**:
   - Change cron expression back to `0 1,4,6,9,12,16,19,22 * * *`
   - Activate workflow

2. **Monitor Initial Executions**:
   - Check first 3-5 scheduled runs
   - Verify data accumulation
   - Watch for any errors

3. **Setup Backups**:
   - Backup `/data` directory daily
   - Export workflows weekly

4. **Optional Enhancements**:
   - Add Slack/Email notifications as WhatsApp alternative
   - Implement SQLite migration when file > 10MB
   - Add dashboard for price trends visualization

## Support

For issues during testing:
- Check n8n execution logs
- Review SETUP.md for configuration
- Consult design.md for architecture details
