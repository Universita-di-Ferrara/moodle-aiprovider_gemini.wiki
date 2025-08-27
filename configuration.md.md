# Configuration

Go to: Site administration > Plugins > AI providers > Gemini API provider

## API key

1. Get an API key from Google AI Studio: `https://aistudio.google.com/apikey`.
2. Paste it in "Gemini API key".
3. Save changes.

## Rate limiting

- Enable site-wide rate limit and set the allowed requests/hour (default 100).
- Enable user rate limit and set requests/hour per user (default 10).

These limits help control costs and prevent abuse.

## Models and endpoints

- Text generation and summarisation
  - Default model: `gemini-2.5-flash`
  - Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
  - Optional system instruction per action

- Image generation
  - Default model: `imagen-3.0-generate-002`
  - Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/imagen-3.0-generate-002:predict`

Available models are fetched from Google's API when the API key is set.

> Refer to Moodle's guidance for structuring plugin docs: [Moodle Plugin documentation guidelines](https://moodledev.io/general/community/plugincontribution/documentation). 