# Crypto Price Predictor

## Description
Analyze short-term crypto price movements, predict the next 30-second direction, and provide brief reasoning.

## Usage
User request examples:
- "Predict BTCUSDT"
- "Analyze ETHUSDT"
- "Is it a good entry now?"
- "BTC outlook?"

## Parameters
- symbol: trading pair (BTCUSDT, ETHUSDT, SOLUSDT)

## Action
1. Call the backend API `https://shorttermpredictionbackend-production.up.railway.app/api/v1/predict`.
2. Format the prediction into a readable, professional message.
3. Return the message to the user.

## API Details
- Method: `POST`
- URL: `https://shorttermpredictionbackend-production.up.railway.app/api/v1/predict`
- Headers: `Content-Type: application/json`
- Body:
  ```json
  { "symbol": "BTCUSDT" }
  ```
- Response (success):
  ```json
  {
    "success": true,
    "data": {
      "symbol": "BTCUSDT",
      "direction": "UP",
      "confidence": 0.73,
      "reasons": ["..."],
      "risks": ["..."],
      "keyFeatures": { "return5s": 0.0015 },
      "timestamp": 1708944000000,
      "validUntil": 1708944030000
    }
  }
  ```
- Response (error):
  ```json
  { "success": false, "error": "reason" }
  ```

## Response Template (Professional)

Use the following structure for replies. Adapt values from the API response and omit sections that are empty.

```
📊 {SYMBOL} 30s Prediction

🎯 Direction: {DIRECTION_LABEL} ({DIRECTION_RAW})
💪 Confidence: {CONFIDENCE_PERCENT}%
⏳ Validity: {VALIDITY_SECONDS}s

🧠 Core Signals
{REASONS_BULLETS}

⚠️ Risks & Contradictions
{RISKS_BULLETS}

📌 Key Metrics
• Return 5s: {RETURN_5S}
• Return 30s: {RETURN_30S}
• Volume Ratio 5s: {VOLUME_RATIO_5S}
• Order Imbalance: {ORDER_IMBALANCE}
• Funding Rate: {FUNDING_RATE}

Disclaimer: This is informational analysis only. No automated trading.
```

### Formatting Rules
- `DIRECTION_LABEL` mapping:
  - `UP` -> `Bullish`
  - `DOWN` -> `Bearish`
  - `NEUTRAL` -> `Neutral`
- `CONFIDENCE_PERCENT` = `round(confidence * 100)`
- `VALIDITY_SECONDS` = `max(0, (validUntil - timestamp) / 1000)`
- `REASONS_BULLETS` / `RISKS_BULLETS`:
  - If empty, replace with `• No dominant signals` or `• No major risks detected`
- `Key Metrics` values come from `keyFeatures` when available; if missing, omit that line.

## Notes
- Only BTCUSDT, ETHUSDT, SOLUSDT are supported.
- Prediction is informational only; users must decide independently.
- No automated trading.
- `direction` can be UP / DOWN / NEUTRAL and should be mapped to Bullish / Bearish / Neutral.
- `risks` may be empty.
