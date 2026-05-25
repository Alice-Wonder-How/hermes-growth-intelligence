Run the Growth Intelligence monitor for the configured company/category.

Inputs:
- Config file: ./examples/config.example.yaml
- Lookback: last 7 days
- Output directory: ./digests
- Audience: Growth and PMM team
- Delivery style: concise Telegram-ready Markdown

Instructions:
1. Read the config.
2. Collect public updates from listed sources.
3. Classify and score updates using the Growth Intelligence signal taxonomy.
4. Produce a Markdown digest with:
   - Executive summary
   - Top signals
   - Why each signal matters
   - Recommended actions
   - Collection warnings
   - Source links
5. If no meaningful updates are found, say so briefly and include sources checked.
6. Do not expose credentials, private account data, cookies, or local secrets.
7. Return the final digest as the final response.
