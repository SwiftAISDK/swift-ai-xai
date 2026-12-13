# Changelog

## 1.6.1

- Refresh the xAI request identity to 5.0.62 and validate known Responses usage fields while preserving nested extensions in raw usage.
  Compatibility: Normalized token counts and full provider usage are available on unary results and the final streaming part. Malformed known count fields follow the existing decode-error path.
