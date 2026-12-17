# DEMU PDU Selection Assistant

**Answer five questions, get a real rack PDU model — with its certification boundaries stated plainly — in about 30 seconds, instead of days of PDF-and-email back-and-forth.**

Built for Merry Shipmas by Andrés (solo), Ningbo Demu Technology Co., Ltd. (DEMU), a Ningbo-based rack PDU manufacturer.

**Live demo:** https://demupdu.github.io/demu-pdu-assistant/

## The problem

Choosing a rack PDU depends on region and voltage (North America 120V/208V, Europe 230V, Australia 240V), outlet type and count (NEMA 5-15R/5-20R, Schuko, IEC C13/C19 locking), total current, functions (basic distribution, surge protection, metering, remote switching), and certification (ETL for North America, CE elsewhere). Buyers usually work this out through catalogue PDFs and multi-day email threads with a sales engineer. A wrong match is a compliance problem, not a marketing detail — a 380V three-phase unit does not belong in a 120V/208V North American rack, and a certification claim that does not cover the exact model code must not be quoted.

Generic AI chatbots make this worse: they will happily invent a model number, a joule rating, or a certification. In industrial procurement, a confident hallucination costs real money.

## How it works — rules first, AI second

The selection decision is never made by the AI:

1. **Verified product dataset** — 12 real DEMU models compiled from published product data and certificate records. Fields that could not be verified are left empty and flagged "to be confirmed with factory." No prices, no lead-time promises.
2. **Deterministic rules engine** — six hard filters in order: region/voltage compatibility, outlet type, outlet count, current, function subset, certification. Ranking is fully deterministic, so the same inputs always produce the same recommendation. A 380V three-phase model can never enter a North American candidate set — that is a filter rule, not a prompt suggestion.
3. **Open-model explanation layer** — only after the engine has chosen does an open model, reached over an OpenAI-compatible Chat Completions API, explain the result. It receives the engine's structured JSON (requirements, recommended model, alternatives, engine-generated match reasons and confirmation gaps) and may cite only fields present in that JSON; anything missing becomes "to be confirmed with factory." It is forbidden from mentioning prices, lead times, or unconfirmed parameters.
4. **Honest fallback** — when no standard model fits, the tool says so, itemizes the gaps, and routes the buyer to OEM confirmation. The model is not allowed to rewrite that core message.

```mermaid
flowchart LR
  A[5-question wizard] --> B[Rules engine<br/>6 hard filters]
  B --> C[Recommendation + gaps<br/>structured JSON]
  C --> D[Open model<br/>explanation only]
  D --> E[Result card<br/>certification scope + quote entry]
  B -->|no match| F[Honest OEM fallback]
```

## AI usage

- The explanation layer runs over an OpenAI-compatible Chat Completions API and was **tested live on ASI:One (`asi1-mini`)** during the build — Scenario 1 below answered in 1.7s with the correct ETL Control No. 5027349.
- Nebius Token Factory is supported through the same interface (**integration ready**); it is not claimed as a live channel for this build.
- The demo presenter supplies the API key in-page; it is held in browser memory only and never embedded in code. With no key, or if a call fails, the UI falls back to a clearly labeled rule-based summary — the selection itself never depends on the AI.
- The explanation panel shows the actual model name and response status for each call: the model that answered is the model that gets named.

## Demo scenarios

1. **North America, 15A, ETL required** (120V, 8× NEMA 5-15R, 15A, surge, ETL) → **DMCN-1UT-Us8-KxFs**, with the certification scope shown on the result card: the model code falls within the ETL ATM 2511 construction rule (UL 1363 + UL 1449, Intertek Control No. 5027349).
2. **Europe, Schuko, 16A** (230V, 6× Schuko, 16A, surge, CE) → **DMYC-1U-G6-KF** under its SGS CE basis, with the surge joule figure flagged "to be confirmed with factory" instead of invented.
3. **North America, 208V smart metering** (per-outlet metering, remote switching, ETL) → **no standard model matches**: current smart models meter total input, 208V smart variants are an OEM/development path, and the 380V three-phase smart model is explicitly excluded from North American results. The tool itemizes each gap and offers the OEM path.

## Certification honesty

ETL is shown only for models whose model codes fall within the ETL ATM 2511 construction rule, and the scope wording travels with the recommendation. Everything else is presented under its CE basis or flagged as to-be-confirmed. Unverified parameters (a surge joule figure, a plug spec, a protocol version) appear as explicit confirmation points for the quote stage rather than being quietly filled in by the model.

## Tech stack

- Static web app (HTML/CSS/JavaScript), five-step wizard with progress state and editable answers, deployed on GitHub Pages as a single `index.html`.
- Deterministic JavaScript rules engine with reproducible ranking and engine-generated match reasons and gap lists.
- Versioned JSON product dataset (12 models), with unverified fields explicitly nulled and flagged.
- Result cards link to the model's everoyal.com product page where published, and to the GET A QUOTE contact entry.

## Run it

Open the live demo above, or serve `index.html` from any static host. To see a live AI explanation, select the ASI:One provider in the settings area and paste an ASI:One API key (kept in tab memory only). Without a key, the assistant still works end-to-end and shows the labeled rule-based summary.

## What's next

- Embed on everoyal.com as the catalogue's guided-selection entry (subject to the site's normal draft-and-verify publishing process).
- Grow the dataset from 12 models toward the full Basic / Metered / Smart catalogue as factory confirmations close the flagged fields.
- Turn "no match" results into a product-development signal — the fallback scenario already captures exactly which 208V smart configurations buyers ask for.
- Pass the structured requirement + recommendation into the quote workflow, so sales starts from the buyer's five answers instead of a blank email.
