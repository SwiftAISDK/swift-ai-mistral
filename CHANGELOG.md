# Changelog

## 1.4.1

- Separate Mistral reasoning tokens from text tokens on completed and streamed chat responses. Preserve the raw usage object.
  Compatibility: Total output tokens are unchanged. Text tokens now exclude reasoning when the provider supplies a reasoning count.
