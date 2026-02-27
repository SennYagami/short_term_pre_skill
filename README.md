# Crypto Price Predictor — Skill

This skill connects to the Short-Term Crypto Signal Engine backend and returns a professional, explainable prediction for the next 30 seconds.

## Capabilities
- Supports BTCUSDT / ETHUSDT / SOLUSDT
- Direction + confidence + reasons + risks
- No automated trading — informational only

## Install

```bash
git clone https://github.com/SennYagami/short_term_pre_skill \
  && cd short_term_pre_skill \
  && cp SKILL.md $CODEX_HOME/skills/crypto-predict/SKILL.md
```

> For other runtimes, change `$CODEX_HOME` to `$CLAUDE_HOME` or `$OPENCLAW_HOME`.

## API Base
`https://shorttermpredictionbackend-production.up.railway.app/api/v1/predict`

## Usage Examples
- "Predict BTCUSDT"
- "Analyze ETHUSDT"
- "BTC outlook?"

## Response Format (Professional)
The skill formats the API response into a structured message:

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
```

## Notes
- `direction` maps to `Bullish / Bearish / Neutral`.
- If `reasons` or `risks` is empty, return a neutral fallback line.
- This skill does not place trades; users decide manually.
