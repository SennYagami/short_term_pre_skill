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
2. Format the prediction into a readable message.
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

## Example Response
```
📊 BTCUSDT 30s Prediction

🎯 Direction: 📈 Bullish (UP)
💪 Confidence: 73% (example)

📝 Reasons:
• 5s rapid rise 0.15%, momentum accelerating with volume confirmation
• Order book shows stronger bids and tight spread
• Funding rate positive, short-term long bias

⚠️ Risks:
• Opposing signals or elevated volatility (if any)

━━━━━━━━━━━━━━
⏰ Validity: 30s
```

## Notes
- Only BTCUSDT, ETHUSDT, SOLUSDT are supported.
- Prediction is informational only; users must decide independently.
- No automated trading.
- direction can be UP / DOWN / NEUTRAL and should be mapped to Bullish / Bearish / Neutral.
- risks may be empty.
