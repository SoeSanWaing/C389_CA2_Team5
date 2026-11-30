# Team 5: Member Task Guide v2 (CA2, Scenario 5)

Based on **PRD v0.3** (30 Nov 2026). Each member's section runs in time order, from the first week to the demo. Codes (F, R, S, E, G, N) refer to the PRD.

Timeline used in every section (PRD Section 12): **this week → Lesson 13 → before Lesson 14 → Lesson 14 → term break week 1 → term break week 2 → 3 days before the demo → Lesson 17/18.** Write the real dates for Lesson 14 and the demo day here: ______

---

## Rules that apply to everyone

- **Agree these first (this week):** the spending category list (exact names), the `txn_id` format, the nominated n8n account, the Analyst contract change (`over_budget`), and the page's hosting address.
- **Category names must match exactly** across the `categories` tab, the `budgets` tab and the note titles (`Finance Notes: <Category>`).
- **Contracts:** Spokes talk only through the contracts in PRD 11.1. Any change is agreed in the group chat **before** it is built.
- **No secrets (N6):** No API key, Google credential or token in the repo, report, slides, screenshots or chat. Refer to named n8n credentials only. Crop screenshots.
- **Data (N7):** Made-up figures only. No real personal details.
- **Freeze:** Once the "before" eval run starts, stop changing documents and sample data. Fixed eval prompts are never edited (N8).
- **Test alone first:** Every spoke works on its own with test input before it is merged.
- **Own words (N10):** Report text, lesson sheets and the journal are written in your own words.
- **Ask early:** If you are blocked or behind, say so in the group chat the same day, so work can be reassigned openly.

---

# Member 1: Hub and merge

**You own:** the hub agent, the 7-tool wiring, the system message (R1–R12), the merge.
**Report:** 1.3, 2.1, 2.3. **Presentation:** intro (0–4 min) and wrap-up (22–24 min).

### This week
1. Run or join the meeting that settles the shared agreements above.
2. Make sure the repo skeleton is merged and everyone has access.
3. List the seven tools by their real names. Tools 4 and 5 are baseline tools from Lessons 11–12; put their real names in the system message.

### Lesson 13
4. Build the hub skeleton: Tools Agent, low temperature, window memory keyed to `sessionId`, one call-workflow tool per spoke. Use placeholder tools if a spoke isn't ready.
5. Draft the system message: name every tool, forbid guessing a date or stating a number no tool returned, include R1–R9.
6. Write the `notes_assistant` tool description. It must say when finance is meant instead, and that `doc_title` is the note's exact title.
7. Add R10 (practice and topic questions) and R12 (Coach versus notes) to the system message.
8. Update the Member 1 PRD with R10 to R12 and the topic-scope wording.

### Before Lesson 14
9. Merge everything on the nominated account. Follow the merge checklist in the Member 1 PRD (sub-workflow links, credentials).
10. Confirm finance works through the hub with tool 7 **not yet connected**, so M2 can run the "before" eval.

### Lesson 14 (clinic)
11. Connect `notes_assistant` as tool 7 with M4. Confirm the hub shows **exactly 7 tools**.
12. Get S-8 (spending plus fee schedule in one turn) working from the page, with M3 and M4.
13. Join the combined-turn session with M2, M3 and M4 for report 2.4.

### Term break, week 1
14. After the "after" eval run, fix routing problems. Test E4, E5 and the Coach-versus-notes trap.
15. After **any** prompt change, ask M2 to rerun the whole eval set, not just the failing message.
16. Check S-10 to S-12 route to `notes_assistant`, never to the Coach.

### Stretch: tip turn (only after the core and practice questions are stable)
17. Paste R11 (drafted by M3) into the system message.
18. Check the hub calls `analyse_spending` first, then `notes_assistant` with `doc_title` = `Finance Notes: <Category>`, and never calls `get_advice` for this turn.
19. The hub must not work out which category is over budget itself. It uses the Analyst's `over_budget` flag.
20. If not stable by the cutoff date, remove R11 and log the decision for report 2.5.

### Term break, week 2
21. Freeze the system message and tool description. Save an exact copy for report 2.3.
22. Write 1.3 (guardrails), 2.1 (architecture diagram), 2.3 (**exact, unedited** tool description and system rules), and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
23. Prepare the intro (problem, S5, architecture) and the wrap-up (before vs after results, what we cut).
24. Join the full rehearsal. Check the submission list: report PDF, `.pptx`, final workflow JSON, repo by 23:59.

**Done when:** the hub shows exactly 7 tools; S-1 to S-12 behave as in PRD Section 3; 1.3, 2.1, 2.3 written; Member 1 PRD updated.

---

# Member 2: Logger, Delete, Daily Digest, data tabs, evaluation

**You own:** Logger, Delete Expense, Daily Digest, the `transactions`, `categories` and `budgets` tabs with sample data, test questions with expected answers, and the eval.
**Report:** 2.2 (your rows), 2.4, 2.5 (your part), 3.1, 3.2. **Presentation:** logging, deleting and the digest row (4–8 min).

### This week
1. Agree the `txn_id` format and the category list with the team (for example `YYYYMMDD-amount-description-hash`).
2. Check the baseline column names against your Lesson 10 sheet before changing anything.

### Lesson 13
3. **Logger:** input `{ description, amount, category, date }`, output `{ status, txn_id, reason }`.
   - Same `txn_id` already in the sheet → `status: "duplicate"`, no new row.
   - Unreadable or missing amount, or a category not in `categories` → `status: "refused"` with a reason.
   - Test alone: normal entry, duplicate, missing amount, unknown category.
4. **Delete Expense:** `action: "find"` returns matches only; `action: "confirm"` with one `txn_id` deletes that row only. Zero or several matches → nothing deleted. Test all three cases.
5. **Tabs:** keep baseline names and columns. Add the `school fees` row to `categories` and the matching row to `budgets` (F17). Make sure every category that has a note also has a `budgets` row.
6. **Sample data (F23):** transactions in the month you will run the evals (so "this month" and "yesterday" work), including:
   - the Grab ride from yesterday for S-4;
   - one duplicate for the `txn_id` test;
   - one over-budget category and one under budget;
   - data that lets S-14 show "nothing over budget" (for example a second month or a category with no overspend).
7. Agree the fee schedule figures with M4: instalment amount, due date, and the `school fees` category name, so S-8 has a figure you can check.
8. **Daily Digest:** schedule trigger **once a day** (never every minute, N5) → Analyst → one row in the digest tab. Check the schedule interval before activating.

### Before Lesson 14
9. Read M4's fee schedule and finance notes, then write 2–3 test questions with the correct answer for each document. You are the tester, not the author.
10. Write `eval/expected.md` **before** sending any message: expected tool(s) for every fixed-set message, E1–E5, and S-10 to S-15. Include the Coach-versus-notes trap ("How can I save more?" → `get_advice`).
11. Run the **"before"** eval: merged finance build, tool 7 not connected, fixed set only.
12. Read the tools from the **execution**, not the reply. Screenshot each execution and record results in `eval/`.

### Lesson 14, then term break week 1
13. Run the **"after"** eval: tool 7 connected, fixed set again, plus E1–E5 and S-10 to S-15.
14. Label every failure **prompt**, **tool** or **data**, with the cause, and hand each case to its owner.
15. After any prompt change, rerun the whole set.
16. Run the combined-turn session with M1, M3 and M4 and take the screenshot of **one execution** that calls both `analyse_spending` and `notes_assistant`.

### Term break, week 2
17. Write 2.4, 3.1 (method), 3.2 (results matrix: ID, prompt, expected tools, actual tools, pass/fail), 2.2 (your rows), 2.5 (your part), and your row in Section 5. Write the failures from your own components for 3.4.
18. Give M5 a screenshot and the settings of the digest schedule for report 4.1.

### 3 days before the demo, then Lesson 17/18
19. Rehearse: log an expense, show a duplicate refusal, delete with confirmation, show the digest row.

**Done when:** Logger, Delete and Digest work alone and merged; all three data tabs filled; test questions written; `eval/expected.md` written before testing; before and after runs recorded with screenshots; 2.4, 3.1, 3.2 written.

---

# Member 3: Analyst, Coach, tip turn, finance review

**You own:** Analyst (code only, no language model, with `over_budget`), Coach, the tip turn rule (R11) and its test cases, finance accuracy review of the notes, half of the practice Q&A spot-check.
**Report:** 2.2 (your rows), 3.3. **Presentation:** Analyst, Coach, tip turn (8–12 min).

### This week
1. Agree the Analyst output shape with M1, M2 and M4, including the new `over_budget` flag (contract change, agree in the chat first).
2. Check the baseline `budgets` and Analyst logic against your Lesson 10–11 work.

### Lesson 13
3. **Analyst:** Code nodes only. Input `{ month, category? }`. Output `{ month, totals[{category, spent, budget, remaining, over_budget}], skipped_repeats, skipped_unreadable }`.
   - `over_budget` is true when spent is greater than budget, computed in code.
   - Repeats and unreadable amounts are skipped **and counted**.
   - Test alone with M2's sample rows.
4. **Coach:** receives Analyst output, returns `{ advice }` in **2–3 sentences**, using only figures the Analyst returned. No new numbers, and never quotes notes.
5. Make sure each spoke works alone with test input.

### Before Lesson 14
6. Support M1 in the merge. Check the Analyst and Coach still work through the hub.
7. Help M2 with the "before" eval for finance messages (S-2, S-3).

### Lesson 14, then term break week 1
8. Join the combined-turn session: S-8 needs your Analyst to return the `school fees` figure beside M4's fee schedule answer.
9. After the "after" eval, check finance messages for regressions (G4: finance scores the same or better). Fix problems in your spokes.
10. **Finance accuracy review:** read M4's finance notes and check the advice and key terms are correct and consistent with the budgets. Send corrections to M4.
11. **Spot-check (F22), your half:** once M4 generates the practice Q&A, check your half of the questions against their source chunks. Report any question that includes a fact not in the source. M4 makes the final call.

### Stretch: tip turn (only after the core and practice questions are stable)
12. Draft rule R11 and give it to M1, with test cases: S-13 (over budget, note exists), S-14 (nothing over budget, no notes call), S-15 (over budget, no stored note).
13. Check the Analyst's `over_budget` is correct for every category that has a note.
14. If not stable by the cutoff date, drop it with M1 and log the decision for report 2.5.

### Term break, week 2
15. Write 3.3 (before vs after table) from M2's results: fixed eval set passed, messages that called a tool when none was needed, extension messages passed.
16. Write 2.2 (your rows), the failures from your own components for 3.4, and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
17. Rehearse: ask for spending, show the Coach advice, and (if kept) the tip turn with the Analyst figure beside the cited tip.

**Done when:** Analyst has no language model and returns `over_budget`; Coach uses only Analyst figures; finance review and your half of the spot-check done; R11 and its cases handed to M1; 3.3 written.

---

# Member 4: Pinecone, ingestion, Notes spoke, fee schedule, notes

**You own:** Pinecone index, embeddings, `documents` tab, ingestion with the practice Q&A step, the Notes spoke (citation, refusal, practice branch), the fee schedule and the finance notes, half of the spot-check and the final call on it.
**Report:** 1.1, 1.2, 1.4. **Presentation:** cited answers, practice questions, refusal, combined message (12–17 min).

### This week
1. Decide the embeddings model (Open question 10). It sets the Pinecone index dimension.
2. Agree the category list with M2 and M3, and which topic is left out on purpose (for example investing).
3. Create the Pinecone account (team nominated account or shared team email). Store the API key as a **named n8n credential** only. Check the current free-plan limits on Pinecone's pricing page.
4. Agree the fee schedule figures with M2 (instalment amount, due date, `school fees` category name).

### Lesson 13
5. **Create the index:** dimension matching the embeddings model, cosine similarity, one namespace for the notes.
6. **`documents` tab:** headers in row 1: `doc_id`, `title`, `doc_type`, `category`, `source`, `chunk_count`, `practice_count`, `ingested_at`, `summary`, `status`. Check the assessment brief's names for 1.2 (`document_name`, `category`, `uploaded_at`) and rename if required.
7. **Write the fee schedule first:** sections for tuition per semester, other fees, instalment plan with due dates, late payment fee, refund or withdrawal rule, bursary or subsidy note. Made-up figures, consistent throughout.
8. **Ingestion v1 (notes only):** read text → delete old vectors for the same `doc_id` → split (about 500 tokens, 50 overlap) → embed → insert into Pinecone with metadata `{ doc_id, title, doc_type, type: note, source_chunk }` → append one `documents` row. Chunk ids: `{doc_id}-c{n}`.
9. **Test retrieval alone:** query the index directly and check the right chunks and titles come back before connecting anything to the hub.
10. **Notes spoke:** copy from the Coach. Contract `{ action, question?, doc_title? }` → `{ matched, answer, sources[] }` or `{ documents[] }`.
    - `list`: read `documents` where `status = active`.
    - `ask`: retrieve top-k (about 4), filtered by `doc_title` if given.
    - No chunk passes the similarity threshold → `{ matched: false, answer: "", sources: [] }` with **no model call**.
    - Otherwise call the model with "answer only from these excerpts; if they do not contain the answer, say so".
11. Make sure the spoke works alone with test input.

### Before Lesson 14
12. **Write the finance notes** (after the core `ask` path works): one markdown file per spending category, titled exactly `Finance Notes: <Category>`, with a short summary, key points, key terms and a **Tips** section. Your own words, a few hundred words, no overlap between files. Leave the agreed topic unstored.
13. Ingest the fee schedule and notes. Hand them to M2 (for test questions) and M3 (for the finance accuracy review).
14. **Check-in before Lesson 14:** if you are behind, hand the notes writing to M3 rather than cutting the core.

### Lesson 14, then term break week 1
15. **Practice Q&A step (F18):** after the core is stable, add the ingestion step that writes 2–3 questions with short answers per chunk, **only from that chunk** (nothing for chunks with nothing testable). Insert as `type: practice` vectors, ids `{doc_id}-p{n}`, with `source_chunk`. Record `practice_count`.
16. **Practice branch (F19):** a Code node checks whether the question asks for practice questions. If yes, retrieve only `type: practice` chunks (k about 8, filtered by `doc_title` if given), pick 3 at random, format with answers and source titles. No model call at ask time. No match → the refusal.
17. **Cutoff rule:** if this is not stable by the team's cutoff date, drop it and log it as a scope decision for report 2.5.
18. **Spot-check (F22):** check your half of the generated questions against their source chunks, collect M3's half, and make the final call before the "after" eval run. Record the result in `eval/`.
19. Connect the spoke as tool 7 with M1. Get S-8 working from the page with M1 and M3.
20. Tune the similarity threshold with the trap questions (S-7, S-11, E2): too strict refuses valid questions, too loose lets answers drift.
21. Fix failures from your spoke after the "after" eval, labelling each as prompt, tool or data. Rerun the whole set after any change.

### Stretch: tip turn
22. Check every category note has a clear Tips section and an exact title, and that `ask` with `doc_title` returns the right note with its source. No spoke change is needed.

### Term break, week 2
23. Write 1.1 (extension summary with example input and output), 1.2 (`documents` tab columns, data types, example values), 1.4 (why "a tool, with retrieval" over other patterns), the failures from your own component for 3.4, and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
24. Make a demo checklist: if you ever fall back to the in-memory store, re-ingest everything first.
25. Rehearse: a cited answer, a topic-scoped question, practice questions, a refusal, and the combined message.
26. **At the end of the module:** delete the Pinecone index (N7).

**Done when:** index holds notes and practice Q&A with no duplicates after re-ingestion; `documents` tab has one row per document; fee schedule and notes ingested; S-5, S-6, S-7, S-10, S-11, S-12 behave as in PRD Section 3; spot-check recorded; 1.1, 1.2, 1.4 written.

---

# Member 5: Chat page, deployment, turn log, repo

**You own:** chat page, allowed origin, turn log branch, `agent_log`, repo hygiene.
**Report:** 4.1, 4.2, 4.3. **Presentation:** live deployment demo (17–22 min).

### This week
1. Check the repo skeleton and README folder layout (`site/`, `workflows/final/`, `eval/`).
2. Decide where the page is hosted (for example GitHub Pages) and write down the **exact address** (Open question 6).

### Lesson 13
3. **`agent_log` tab:** headers in row 1 for `{ logged_at, session_id, user_message }`.
4. **Chat page:** `site/index.html` embedding the n8n chat widget pointed at the hub's public chat URL. Serve it from the public address.
5. **Allowed origin:** set it to that exact address (scheme + host, no trailing path), **never `*`** (N4).
6. **Turn log branch:** a branch off the Chat Trigger, **parallel to the agent, never after it** (N3). It appends one row per turn to `agent_log`.

### Before Lesson 14
7. After M1's merge, publish the hub with the public chat trigger.
8. Send S-2 from the page. Check the execution and that one `agent_log` row was written per turn.
9. Search every export for keys or tokens **before every push** (N6). Crop screenshots.

### Lesson 14, then term break week 1
10. Run the five failure cases from the page (PRD 9.4) and record each with a screenshot:
    1. Normal question (S-2).
    2. Workflow switched off: deactivate the hub, send S-2, record the widget's error, reactivate.
    3. Origin not allowed: open the page from another address (for example `localhost`) and send a message.
    4. Tool the agent doesn't have: "Book me a flight to Bangkok".
    5. Empty or whitespace message.
11. Measure response time (PRD 9.5): **cold** = first message after at least 10 minutes idle; **warm** = the next message straight after. Use a stopwatch from send to first reply, plus the n8n execution duration. Three tries each, report the median.
12. If the tip turn (S-13) is kept, send it once from the page and check the execution shows both tools and one `agent_log` row.

### Term break, week 2
13. Export the final workflow JSON from the nominated account into `workflows/final/`. Check it has no secrets. Check `site/` files are in the repo.
14. Get the digest schedule settings and screenshot from M2 for 4.1.
15. Write 4.1 (page URL, allowed origin, daily schedule configuration, UI screenshot), 4.2 (five failure tests), 4.3 (latency table), the failures from your own components for 3.4, and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
16. Make the **backup recording** of a full run.
17. On demo day: have the page already open and warmed up. Tell the audience up front that the first turn is slow. Show at least one refusal.
18. Check the repo is final by 23:59: workflows, site files, no secrets.

**Done when:** the page answers from its own origin; one log row per turn; five failure cases and cold/warm times recorded; final JSON and site files in the repo with no secrets; 4.1, 4.2, 4.3 written.

---

# Items to settle as a team (not yet decided)

- Exact spending category list, and which topic is left out on purpose (Open question 9).
- Analyst contract change: `over_budget` (Open question 12).
- Cutoff dates for the practice-question feature (Open question 11) and the tip turn (Open question 13).
- Embeddings model (Open question 10), `txn_id` format (Open question 3), page hosting address (Open question 6), nominated account (Open question 2).
- Whether the brief requires the `documents` column names `document_name` and `uploaded_at` (Open question 14).
- Real names of baseline tools 4 and 5 (Open question 1).
