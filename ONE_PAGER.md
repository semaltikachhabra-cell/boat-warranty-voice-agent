# Kashti: boAt warranty replacement voice agent

**What it does:** verifies the caller, checks warranty, books a pickup after a clear yes, or raises a ticket. English and Hindi.

**Stack:** Bolna Agent Studio, Bolna-hosted LLM and Syl transcriber, ElevenLabs Turbo v2.5 voice, six custom functions on the Mesa sandbox API.

## Latency (one 3 min 20 s call, from Bolna execution logs)
| Component | Median | Worst | Samples |
|---|---|---|---|
| LLM response | 70 ms | 93 ms | 19 |
| Voice synthesis | 112 ms | 200 ms | 22 |

These are per-component figures as Bolna logs them, not the full gap the caller hears.

## Cost
The same call cost $0.337 across providers (voice 63%, platform 21%, transcription 9%, LLM 7%), about $0.10 per minute. Covered by free credits.

## Business case (assumptions, not boAt data)
A human agent at 6 minutes and Rs 8 per minute costs Rs 48 per call. At the measured $0.10 per minute (about Rs 9, assumed rate Rs 90 per dollar) and 3 minutes, Kashti costs about Rs 27 per call: roughly Rs 21,000 saved per 1,000 calls if no human is needed.

## Results and open issues
Voice tests passed: booking after a clear yes, wrong pincode shares nothing, expired warranty is not booked.
Open: in one call the agent skipped verification and the lookups, then booked with a wrong warranty date. This blocks a pilot. Live call transfer is not set up.
