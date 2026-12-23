# boAt warranty replacement voice agent (Bolna)

Mesa School case study. Mock API and data. Not affiliated with or endorsed by boAt.

Inbound agent: verifies the caller, checks warranty, books a pickup and replacement, raises a specialist ticket when needed. Speaks English and Hindi; the caller says the language name. Live call transfer is planned, not yet set up.

```mermaid
flowchart LR
  C[Caller] <--> STT[STT] --> LLM[LLM + system prompt] --> TTS[TTS] --> C
  LLM <--> API[Mesa sandbox API: verify, order, warranty, slots, book, ticket]
  LLM -.-> H[Transfer Call to human: planned]
```

## Setup
1. Create a Bolna agent, paste `system_prompt.md`, and set `welcome_message.txt` as the welcome message. Use a transcriber and voice that handle Hindi and English.
2. Add each file in `tools/` as a custom function. Replace `<CLASS_KEY>` with the key from the case deck.
3. Optional, not yet done: add Transfer Call with a support number.
4. Run the calls in `test_log.md`.
