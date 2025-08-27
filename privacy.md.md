# Privacy & Security

## Data handling

- No personal data is stored by the plugin.
- Requests include a hashed identifier derived from site ID and user ID.
- Requests are sent to Google Gemini/Imagen endpoints using your API key.

## Settings impacting data

- API key (used for authentication with Google services).
- Model selection (Gemini, Imagen).
- Rate limits (do not affect data content, only frequency).

## Moodle privacy strings

The plugin provides privacy strings indicating:

- Purpose of data transfer: generate AI responses.
- Fields possibly sent: prompt text, model name, image count, response format.

See `lang/en/aiprovider_gemini.php` for the privacy-related strings.

## Compliance

- Designed to align with GDPR and educational privacy expectations by avoiding storage of personal data in Moodle.
- Your Google account and service configuration may determine data retention at Google. Review Google AI privacy documentation.

> Structure inspired by Moodle plugin docs guidance: [Moodle Plugin documentation guidelines](https://moodledev.io/general/community/plugincontribution/documentation). 