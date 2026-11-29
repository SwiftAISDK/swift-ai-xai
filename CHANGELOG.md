# Changelog

## 1.5.0

- Hosted X search and MCP tool calls retain their provider JSON arguments in unary and streaming Responses results. Grok Responses uses per-model reasoning efforts and accepts large completion events with repeated image content. Reviewed npm @ai-sdk/xai 5.0.48 to 5.0.52. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: The deprecated native Chat Completions shim keeps its existing portable reasoning mapping. The Responses changes require the Swift OpenAI release for this pass for the new shared tool lifecycle and event budget. Existing tool selectors remain available.
