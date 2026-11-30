---
name: upwork-freelance-copilot
description: >-
  Complete Upwork job-hunting, proposal drafting, custom proof generation, inbox monitoring, and Canva/vector delivery workflow for Chau Pham (org_uid: 521500541635928065). Use whenever the user asks to scan Upwork jobs ("quét job"), evaluate an Upwork job URL ("check job"), check proposal views/messages, draft cover letters or screening answers, create proposal sample attachments, or prepare editable Canva/vector/KDP client deliverables.
---

# Upwork Freelance Copilot (Chau Pham)

## 1. Upwork MCP Stability & Scanning Protocol
1. **Account**: `org_uid = "521500541635928065"`.
2. **SSE Rate Limit Protection**: Execute **at most 1–2 `upwork__*` MCP calls per turn** (use 1 solo call first when waking an idle SSE session) to avoid `standalone SSE stream: exceeded 5 retries`.
3. **Verification Before Recommending**:
   - Filter with `verified_payment_only=true`.
   - Always call `upwork__find_jobs(action="get")` on top candidates to verify live `connects_cost` (prioritize **7–11 Connects**), `totalHired == 0`, `totalOffered == 0`, `invitesSent == 0`, client hire rate, and exact screening questions.
   - Download and visually inspect client-attached reference files (`read_file`) whenever evaluating a target job in depth.

## 2. Job Evaluation Rubric (Vietnamese Report)
For shortlisted or checked jobs, provide in concise Vietnamese:
- **Overview**: Title, clickable URL, budget/rate, Connects cost, live competition (`invitesSent`, `totalInvitedToInterview`, `totalHired`), client country/rating/hire rate, and Fit Score (`/10`).
- **Reality Card**: Exact deliverable bought; AI's share vs Chau's manual check share; sensible bid; *"Can Chau personally verify 100% of the quality?"* (`YES` / `NO` — mark `NOT YET / DON'T APPLY` if it requires spoken calls, unfamiliar paid software lock-in like `.indd`/`.afpub` without disclosure, or non-VN native literary judgment).
- **Pre-Proposal Fit Teardown**: Honest gaps (`$0` earned / JSS filters, missing software), scope traps, compliance red flags (especially Photoshop/PDF edits that AI safety refused), and clear verdict: `APPLY` / `DON'T APPLY` / `ASK QUESTIONS FIRST`.

## 3. Natural Human Cover Letter Formula (80–110 Words, Zero AI Scent)
- **Length & Structure**: 4–6 short, everyday English sentences (**80–110 words total**). Match Chau's clear, practical written voice so live chat feels 100% consistent.
- **Required Opening & Closing**:
  - Line 1 (`<= 140` chars, visible in Upwork's 2-line preview): `[Required Secret Keyword if any] Hi [Client First Name], I looked at your [draft/brief] and put together a quick sample of your [exact item] (attached PDF) so you can see how it looks.`
  - Body (2–3 short sentences): Plainly state how the sample was made, confirm exact formats/dimensions/turnaround/price, and **honestly disclose tools** when source files are requested (e.g., Canva editable template link / styled Word `.docx` / pure SVG rather than `.indd`/`.afpub`).
  - Closing question (1 short sentence): Ask one specific, easy-to-answer question about their file/print spec.
  - Sign-off: `Best regards,\nChau Pham`

### Ban List in Proposals & Messages
- **NO** em-dashes (`—`) or semicolons chaining marketing clauses.
- **NO** AI giveaway words: `bespoke`, `elevate`, `seamless`, `crystal clear`, `cohesive ecosystem`, `scroll-stopping`, `delve`, `thrilled`, `spearhead`.

## 4. Attachments vs. Editable Source Deliverables
1. **Proposal Stage (Mockup Preview PDF)**:
   - Build a clean `< 2 MB` visual proof from the client's actual reference/brief, copy to `D:\GEMINI DEMO\Antigraphity\Pham-Thi-Minh-Chau-Portfolio\`, visually inspect every page with `read_file` (checking text wrapping, glyph support, and margins), and scan to ensure **zero `@`, emails, phone numbers, or raw external URLs**.
   - Remind Chau **not** to import flattened presentation PDFs into Canva (which triggers OCR font scrambling).
2. **Interview / Production Stage (Real Production & Editable Source Files)**:
   - **Vector / Print Prepress (Stickers, Logos, Cutlines)**: Build genuine **100% pure-vector `.svg` + OCG-layered `.pdf`** (`fontTools` outlined curves, `0` raster images, exact physical `mm` TrimBox & `CutContour` layer) + `300 DPI` transparent PNG.
   - **Editorial / Cards / Ebooks / Social Graphics (`Canva Editable Source`)**: Use the connected **`canva_canva` MCP** (`create-upload-url` for clean background/photo assets + `create-design` / `edit-design` with native `add_text`, `insert_fill`, `insert_shape` layers). Have Chau apply the built-in OFL font family inside Canva UI in 1 minute, then export Print/Interactive PDF + **Canva Template Link** as the client's genuine editable source file.
