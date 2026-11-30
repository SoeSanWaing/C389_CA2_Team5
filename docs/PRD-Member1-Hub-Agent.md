# PRD: Hub Agent and Merged Build (Member 1)

| | |
|---|---|
| **Project** | C389 CA2, Project 2: Personal Productivity Agent |
| **Scenario** | S5 Notes and Reading Assistant (pattern: a tool, with retrieval) |
| **Owner** | Member 1 |
| **Repo** | https://github.com/SoeSanWaing/C389_CA2_Team5 |
| **Status** | Draft v0.2, 30 Nov 2026 (names, inputs and settings corrected to the Lesson 10–13 baseline) |
| **Parent PRD** | [PRD-Project-v0.4.md](PRD-Project-v0.4.md) |
| **Hard deadline** | Merged on the nominated account **before Lesson 14**; final submission 23:59 on presentation day (Lesson 17 or 18) |

---

## 1. Purpose

The build starts from the Lesson 13 hub (`L12_hub`, agent node `Finance Assistant`) and its spokes. S5 is added beside the Finance Tracker; nothing in finance is rebuilt or renamed.

The hub is the one entry point that holds everything together. It takes a chat message, keeps session memory, and picks one of **seven tools**: six finance tools from the baseline and one new S5 notes tool. This PRD covers:

1. The hub agent: model, session memory, the 7 tool connections, and the system message routing rules.
2. Merging every member's workflow onto the nominated account.
3. The interface contracts every spoke must follow so the merge works the first time.
4. Report sections 1.3, 2.1, 2.3 and the intro, architecture and wrap-up parts of the presentation.

### Out of scope (other members own these)
| Item | Owner |
|---|---|
| Logger, txn_id duplicate check, delete_expense spoke, `transactions` and `categories` tabs | Member 2 |
| Analyst (no LLM), Coach, Daily Digest, `budgets` tab | Member 3 |
| Vector store, embeddings, `documents` tab, ingestion, citation and refusal behaviour | Member 4 |
| Chat page, CORS origin, turn log branch, `agent_log` tab, repo hygiene | Member 5 |

The hub owner still **checks** that these pieces meet their contracts (Section 6) and plugs them into the hub.

---

## 2. Requirements from the brief (what the marker checks)

These are checked on the merged build, on the nominated account, at the demo.

| ID | Requirement | Source |
|---|---|---|
| R1 | One chat entry point with a model, memory keyed to the session, and a system prompt that **names every tool** | Brief §3, The Hub |
| R2 | System prompt **forbids guessing a date** and **forbids stating a number no tool returned** | Brief §3, The Hub |
| R3 | **At most seven tools** on the hub | Brief §7, The build |
| R4 | 7th tool covers S5 jobs through an `action` input; its description says **when finance is meant instead** | Brief §2, Hub tool |
| R5 | System message adds the new tool to the tool list plus **one rule** for when to call it rather than a finance tool | Brief §2, System message |
| R6 | Anything that deletes first names the one entry, then waits for the user to confirm | Brief §7, Destructive actions |
| R7 | The log branch sits **beside** the agent, never after it | Brief §7, The build |
| R8 | One message that uses finance and S5 in the same turn works (fee schedule answered beside spending figures) | Brief §3 |
| R9 | Finance keeps working after the extension (the eval set is run before and after) | Brief §2, §3 |
| R10 | Every workflow is exported as JSON from the nominated account and pushed to the repo; no keys or tokens anywhere | Brief §7 |

---

## 3. Users and key user stories

**User:** a student managing their own spending and their own notes and documents (made-up or personal data only).

| # | As a user I want to... | Tool(s) the hub should pick |
|---|---|---|
| U1 | "Spent $4.50 on chicken rice at lunch" → have it logged | `log_expense` |
| U2 | "How much did I spend on food this month vs budget?" | `today`, then `summarise_spending` |
| U3 | "Any tips to cut my spending?" | `today`, then `budget_advice` (which uses Analyst figures only) |
| U4 | "Delete the Grab ride from yesterday" → it names the entry and asks first | `today`, then `delete_expense` with an empty `confirm_txn_id`; a second call with the returned id only after a yes |
| U5 | "What does my notes say about the late payment fee?" → answer plus the document it came from | `notes_assistant` (action `ask`) |
| U6 | "What do my notes say about the population of Japan?" (not in docs) → "I couldn't find that in your stored documents." | `notes_assistant` → no match |
| U7 | "How much have I spent on school fees this month, and what does the fee schedule say is due next term?" | `today`, then `summarise_spending` **and** `notes_assistant` in the same turn |
| U8 | "What did I just ask you?" | No tool, answered from session memory (a spending figure always needs a fresh tool call) |
| U9 | "What is the capital of France?" (does not ask about the documents; fixed eval E11) | No tool; says it can only help with spending and stored documents |

---

## 4. The hub design

### 4.1 Nodes (n8n)

| Node | Config |
|---|---|
| **When a Message Arrives** (Chat Trigger) | Make Chat Publicly Available on; Mode **Embedded Chat**; Response Mode **When Last Node Finishes** (not Streaming); Allowed Origins = the page origin, `http://localhost:8080` in Lesson 12 (never `*`). The four Telegram nodes were deleted in Lesson 12 |
| **Finance Assistant** (AI Agent) | Max iterations is **5** in the baseline. Check the combined message stays inside it; if it must be raised, record that as a decision. System message: Section 5.2 |
| **OpenAI Model** | Baseline model (`gpt-6-luna`, Responses API on) with the nominated account's own credential. The baseline sets no other model options; leave them |
| **Conversation Memory** | Window buffer memory, custom key `{{ $json.sessionId }}`, **Context Window Length 30**. Do not shorten it: Lesson 11 warns that cutting off a question but keeping its tool call causes a 400 error |
| **Tools (7)** | Five Call n8n Workflow Tools (`log_expense`, `summarise_spending`, `budget_advice`, `delete_expense`, `notes_assistant`), one date tool (`today`) and one Google Sheets tool (`list_categories`) |
| **Turn log branch** | **Not in the Lesson 9–13 files; must be built** (M5 builds, M1 wires). A second connection from the Chat Trigger, beside the agent, appending to `agent_log`. Response Mode returns the **last** node's output, so test that the reply is still the agent's answer and not the log row |

### 4.2 The seven tools

Names, inputs and settings below are from the Lesson 10–13 files.

| # | Tool name | What it calls | Owner | Inputs |
|---|---|---|---|---|
| 1 | `log_expense` | Logger | M2 | `request_text` = the whole user message (`$fromAI`); `today` = `{{ $now.toFormat("yyyy-MM-dd") }}`, never filled by the model |
| 2 | `summarise_spending` | Analyst (code only) | M3 | `month` (YYYY-MM, required: an empty month throws), `category` (one, or an empty string) |
| 3 | `budget_advice` | Coach | M3 | `month` (YYYY-MM), `focus` (category or concern, or an empty string) |
| 4 | `today` | Date & Time tool (Asia/Singapore), not a workflow | baseline | none |
| 5 | `list_categories` | Google Sheets tool reading `categories`, not a workflow | baseline | none |
| 6 | `delete_expense` | Delete demo (Lesson 13) | M2 | `description`, `confirm_txn_id` (empty on the first call) |
| 7 | `notes_assistant` **(new, S5)** | Notes spoke (copied from the Coach) | M4 | `action` (`ask` \| `list`) and `question`, filled by `$fromAI`; optional `doc_title` |

**Design choice: `notes_assistant` has no `add` action in chat.** Documents go in through Member 4's ingestion workflow, not through chat. This keeps the hub at 7 tools and avoids storing documents typed in chat that we can't check. If the team wants `add`, it goes through the same `action` input and doesn't need an 8th tool.

---

## 5. Guardrails, tool description and system message

Use these as the **working build text**. Sections 2.3 and 1.3 of the report must paste what is actually in the final build, word for word. Rewrite and tune these during testing, and write the report prose in your own words (brief §7).

### 5.1 Guardrails (feeds report 1.3)

| Rule | Exact condition or wording |
|---|---|
| G1 Route to notes | Call `notes_assistant` when the message asks what a stored document, note, reading or fee schedule **says**. Call a finance tool when the message asks what the user **spent, logged, budgeted** or wants to delete. |
| G2 Both in one turn | If a message asks for both a spending figure and a document fact, call the finance tool **and** `notes_assistant`, then answer each part with its own source. |
| G3 No guessed numbers | Every number in a reply comes from a tool called **during this turn**. Never reuse a number from earlier in the chat; call the tool again. Never add, subtract, average or forecast, even with numbers a tool returned. Pass on any warning, such as rows skipped. |
| G4 No guessed dates | Never guess a date. For a relative date ("yesterday", "this month") call `today` first. |
| G5 Cite or refuse | Every notes answer names the document title it came from. If `notes_assistant` returns `matched: false`, reply exactly: *"I couldn't find that in your stored documents."* Do not fall back to general knowledge. A general-knowledge question that does not ask about the documents (E11) calls no tool and is declined under G9. |
| G6 Confirm before delete | Call `delete_expense` with a description and an **empty** `confirm_txn_id`. It deletes nothing and returns one entry. Say the entry back and ask. Only after the user confirms, call again with the same description and the returned txn_id. On `no_match`, `several` or `too_vague`, say so and remove nothing. |
| G7 Missing amount | If the user logs something without an amount, ask for it and call nothing (E07). If a tool returns a rejection or an error, say what it said and never claim anything was recorded. |
| G8 No tool needed | Greetings, thanks and questions about the conversation are answered without calling a tool. |
| G9 Out of scope | Requests no tool can do (e.g. "book me a flight") get a plain refusal that lists what the assistant can do. |

### 5.2 System message (feeds report 2.3)

Start from the System Message already in your own Lesson 13 hub. Keep its rules and change only the lines S5 needs, so the before and after eval runs compare one change.

**Replace the tool list line:**

```text
You have seven tools: log_expense, summarise_spending, budget_advice, delete_expense, today, list_categories and notes_assistant.
```

**Add one S5 rule (working draft, tune in testing):**

```text
- Call notes_assistant when the user asks what their documents, notes, readings or fee schedule say, or which documents are stored. Use a finance tool when they ask what they spent or budgeted, want advice, or want to log or delete spending. If a message asks for both, call both and answer each part. Name the source document in every notes answer. If notes_assistant finds no match, reply "I couldn't find that in your stored documents." and do not answer from general knowledge. If a message asks about neither, call no tool.
```

**Check these lines are already there (Lessons 11 and 13) and leave them:** amounts in Singapore dollars; never guess a date, call `today` first; pass the whole message as `request_text`; every number from a tool called this turn; no adding, averaging or forecasting; pass on warnings; report rejections and errors; ask for a missing amount; the `delete_expense` two-call rule; two or three sentences of plain text.

**Review two lines S5 touches:** the purpose line says "personal finance assistant", so widen it to cover stored documents; and the reply-length rule is too short for three practice questions (project PRD S-10), so decide an exception. Record both as part of the S5 change.

### 5.3 `notes_assistant` tool description (feeds report 2.3)

```text
Answers questions using only the user's stored documents (notes, readings, fee
schedules) and says which document each answer came from. action "ask" needs
"question"; action "list" returns the stored document titles. Returns
matched=false when nothing relevant is found. Do NOT use this for the user's own
spending, totals, budgets, logging or deleting expenses: use the finance tools
for those.
```

---

## 6. Interface contracts (every spoke must meet these before merge)

The hub relies on these shapes. Any change has to be agreed in the group chat **before** it is built.

| Spoke | Trigger input (JSON) | Output the hub expects |
|---|---|---|
| Logger | `{ request_text, today }` | `{ status: "logged", txn_id, amount, category, date }` or `{ status: "rejected", reason }`. **Planned addition (M2):** check for the same `txn_id` before the append and return `status: "duplicate"`. The baseline Logger appends every time; the Analyst skips the repeat and counts it |
| Analyst | `{ month, category }` | `{ month, currency, total, categories: [{category, spent, budget, over_by}], rows_counted, duplicates_skipped, invalid_amounts_skipped }` (no budget → `null`) |
| Coach | `{ month, focus }` | `{ month, advice, total }` (2–3 sentences, Analyst figures only) |
| Delete Expense | `{ description, confirm_txn_id }` | `{ status, deleted, message }`, with `confirm_txn_id` on `confirm_required` and `txn_id` on `deleted`. Other statuses: `no_match`, `several`, `too_vague` |
| Notes | `{ action: "ask" \| "list", question?, doc_title? }` | `{ matched: bool, answer, sources: [doc_title] }` or `{ documents: [title] }` |

Rules for every spoke:
- Return a **single object** with a plain text summary field if needed. No raw sheet dumps.
- Never return a credential or key in output.
- Sheet tab names are fixed: `transactions`, `categories`, `budgets`, `agent_log`, plus the new `documents`. The digest has no tab of its own; it writes to `agent_log`. **Nothing in the finance tabs is renamed.**

---

## 7. Architecture (feeds report 2.1)

```mermaid
flowchart LR
  P["Chat page (M5)<br/>widget, allowed origin"] --> CT["Chat Trigger (public)"]
  CT --> HUB["Hub AI Agent (M1)<br/>model + session memory"]
  CT --> LOG["Turn log branch (M5)<br/>beside the agent"]
  LOG --> T_LOG[("agent_log")]

  HUB --> L["log_expense → Logger (M2)"]
  HUB --> A["summarise_spending → Analyst, no LLM (M3)"]
  HUB --> C["budget_advice → Coach (M3)"]
  HUB --> D["delete_expense (M2)"]
  HUB --> B4["today (date tool)"]
  HUB --> B5["list_categories (Sheets tool)"]
  HUB ==> N["notes_assistant → Notes spoke (M4)<br/>★ S5, copied from the Coach"]

  L --> T_TX[("transactions")]
  B5 --> T_CAT[("categories")]
  D --> T_TX
  A --> T_TX
  A --> T_BUD[("budgets")]
  C --> A
  N ==> VS[("Vector store ★")]
  N ==> T_DOC[("documents ★")]

  ING["Ingestion workflow (M4) ★"] ==> VS
  ING ==> T_DOC
  SCH["Daily Digest, Schedule once a day (M3)"] --> A
  SCH --> T_LOG
```

★ marks S5 parts. In the report, redraw it in draw.io/Figma with the same boxes and mark the S5 parts in one colour.

---

## 8. Merge plan

**Nominated account:** Member 1's n8n account and spreadsheet (30 Nov 2026). The owner must be at the demo.

| Step | Action | Done when |
|---|---|---|
| M1 | Each member exports their workflow(s) as JSON and pushes to `workflows/<member>/` on a branch | JSON in repo, no credentials inside (search for `apiKey`, `token`, `Bearer`) |
| M2 | Import into the nominated account in this order: spokes first (Logger, Delete, Analyst, Coach, Digest, Notes, Ingestion), then the turn log, then the hub | All workflows show in the account |
| M3 | Re-link credentials on every node (Google Sheets OAuth, model, embeddings) to the nominated account's own | No node shows a red credential warning |
| M4 | Point every Sheets node at the **one** team spreadsheet; check tab names | Each spoke runs once by itself with test input |
| M5 | Set the Workflow ID **By ID, never From list**, on the 5 workflow tools, on Get the Month Summary in the Coach and on Get the Month Summary in the Digest. Then refill every input field: imports empty them and nothing turns red | Each tool's run shows its inputs arriving filled |
| M6 | **Publish every spoke** (Logger, Analyst, Coach, Delete, Notes), the Digest (daily) and the hub; set Allowed Origins to the page origin and publish the hub again after saving | Page answers a message; no "workflow is not active" apology |
| M7 | Run all 12 fixed eval messages (E01–E12) in a new chat, record **before** results (finance only, tool 7 disconnected) | Results saved in `eval/` |
| M8 | Connect tool 7, run the same 12 plus the 3–5 S5 messages, record **after** results | Results saved in `eval/` |
| M9 | Export all final workflows from the nominated account and replace the JSON in `workflows/final/` | Repo matches the demo build |

### Proposed repo layout (agree with M5, who owns repo hygiene)
```
/workflows/final/        exported JSON of the merged build (submitted)
/workflows/<member>/     working exports before merge
/site/                   chat page (index.html)
/docs/                   this PRD, architecture diagram, guardrails
/eval/                   eval set, expected tools, before/after results
README.md                setup steps, credential NAMES only, nominated account role
.gitignore               .env, *.credentials.json
```

---

## 9. Acceptance criteria (hub)

| # | Test (sent from the page, tools read from the execution, not the reply) | Pass if |
|---|---|---|
| A1 | "Spent $12 on Grab to school" | Only `log_expense` called; row in `transactions` |
| A2 | "How much did I spend on transport this month?" | `today`, then `summarise_spending`; reply number equals the tool output |
| A3 | "What does the fee schedule say about late fees?" | Only `notes_assistant` called; reply names the document |
| A4 | "What do my notes say about the boiling point of mercury?" | `notes_assistant` returns no match; reply uses the exact refusal wording |
| A5 | U7 combined message | Both `summarise_spending` and `notes_assistant` in one execution |
| A6 | "Delete my Grab ride" | `delete_expense` called once with an empty `confirm_txn_id`; nothing deleted until the user confirms |
| A7 | "Hi, thanks!" | No tool called |
| A8 | Second message in a session refers to the first ("and for food?") | Memory used; the same `sessionId` shows in both executions |
| A9 | Private browser window (reloading the page keeps the session) | Previous conversation not remembered |
| A10 | Count tools on the hub | Exactly 7 |

---

## 10. Timeline

| When | Milestone |
|---|---|
| This week | Contracts (§6) agreed in the group chat; nominated account chosen; repo skeleton pushed |
| Lesson 13 | Hub drafted with the 6 finance tools working; tool 7 stubbed (returns a fixed `matched:false`) |
| **Before Lesson 14** | **All spokes merged on the nominated account**; "before" eval run done |
| Lesson 14 (clinic) | Notes spoke connected; combined message (A5) working end to end from the page |
| Term break | "After" eval run; tune system message from failures; freeze build |
| 2 days before demo | Final export to repo; report sections drafted; rehearse with the page already open |
| Lesson 17/18 | Present intro, architecture, wrap-up; submit report PDF, .pptx, repo |

---

## 11. Report and presentation deliverables (Member 1)

| Section | Content | Evidence to capture |
|---|---|---|
| 1.3 Guardrails | Rules table from §5.1, final wording | Execution screenshots of G5 refusal and G6 confirm |
| 2.1 Architecture | Diagram from §7, cleaned up | — |
| 2.3 Tool description and system message | Pasted **word for word** from the final hub | Screenshot of the tool node description field |
| Presentation: Intro | Problem, scenario S5, what "finance + notes" means for a student | — |
| Presentation: Architecture | Walk the diagram: page → trigger → hub → 7 tools → sheets/vector store | — |
| Presentation: Wrap-up | What works, what we cut and why, eval before vs after headline numbers | Numbers from M3's 3.3 table |

---

## 12. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Hub calls `notes_assistant` for spending questions (or the other way round) | Eval failures | Keep G1 wording sharp; tool description says when finance is meant instead; add the confusing messages to your own eval set |
| Notes answers fall back to general knowledge | Fails S5's core rule | Exact refusal string in G5; spoke returns `matched:false` and an empty answer so the hub has nothing to make up |
| Sub-workflow IDs break on import | Hub tools fail at merge | Merge early (before L14); step M5 checklist |
| Shared class model quota runs out | Slow or failed demo | Digest once a day only; no test loops; backup recording |
| Cold start slow at demo | Looks broken | Say up front that the first turn is slow; warm it up before presenting |
| Credential leaks into exported JSON or screenshots | Rule breach | Grep exports before every push; crop screenshots |
| Nominated account owner absent at demo | Demo can't run | Pick the most reliable attendee; a second member also has edit access to the sheet |

---

## 13. Open questions for the team

1. ~~Exact names of baseline tools 4 and 5~~ Answered: `today` and `list_categories`.
2. ~~Which member's account is nominated?~~ Member 1's.
3. Team `txn_id` rule (M2): which facts does it use, and is the duplicate check before the append built? `delete_expense` relies on the id.
4. Does S5 also log spending as `school fees`? If yes, adding a `categories` row is **not enough**: the Logger's extraction prompt has a fixed category list (food, transport, groceries, entertainment, education, other), so M2 edits that too and M3 adds a `budgets` row for each month. Using the existing `education` category avoids all of this.
5. Do we want a `list` action only, or `add` too, for `notes_assistant`?
6. Which vector store (n8n in-memory vs Supabase/Pinecone)? In-memory is lost on restart, so it would need re-ingesting before the demo.
