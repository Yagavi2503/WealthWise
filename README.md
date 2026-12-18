# wealthWise

## Gemini configuration

Set `GEMINI_API_KEY` in the Flask server's environment before starting the app. Use your hosting provider's secret settings in production. Do not put the key in source code, browser JavaScript, or Git. Without it, the web pages still load, but the AI endpoints return HTTP 503.
