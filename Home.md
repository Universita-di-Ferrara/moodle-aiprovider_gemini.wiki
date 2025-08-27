# Gemini API Provider for Moodle

A Moodle AI provider integrating Google's Gemini models with Moodle's AI framework. Supports text generation, image generation, and text summarisation with configurable rate limiting and privacy-first design.

- **Source code**: `aiprovider_gemini`
- **Moodle version required**: 4.1+ (`$plugin->requires = 2024100100`)
- **Current version**: 2025082700
- **License**: GNU GPL v3

> Documentation structure inspired by Moodle plugin docs guidance. See: [Moodle Plugin documentation guidelines](https://moodledev.io/general/community/plugincontribution/documentation).

## Quick start

1) Install the plugin
- Place the plugin in your Moodle instance (see Installation)
- Go to Site administration > Notifications to complete installation

2) Configure the provider
- Site administration > Plugins > AI providers > Gemini API provider
- Paste your Google AI Studio API key: `https://aistudio.google.com/apikey`
- Optionally set site-wide and per-user rate limits

3) Use it
- AI features appear in supported Moodle areas via the core AI framework
- Choose models (e.g., `gemini-2.5-flash`, `imagen-3.0-generate-002`) per action

## What it can do

- Text generation (Gemini)
- Text summarisation (Gemini)
- Image generation (Imagen)

## Next steps

- Read the [Installation](installation.md)
- Configure the [API key, rate limits, models](configuration.md)
- Explore [Usage](usage.md)
- Review [Privacy & Security](privacy.md)
- See [Troubleshooting](troubleshooting.md) 