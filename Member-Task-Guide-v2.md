# Team 5: Member Task Guide v3 (CA2, Scenario 5)

Based on **PRD v0.7** (14 Dec 2026). Each member's section runs in time order, from the first week to the demo. Codes (F, R, S, E, X, G, N) refer to the PRD. Companion file for tool 7: `Member1-Notes-Spoke-Integration-Guide.md`.

Timeline used in every section (PRD Section 12): **this week → Lesson 13 → before Lesson 14 → Lesson 14 → term break week 1 → term break week 2 → 3 days before the demo → Lesson 17/18.** Write the real dates for Lesson 14 and the demo day here: ______

**What changed since v2 (read this first):**
- **Tool names are settled:** `log_expense`, `summarise_spending`, `budget_advice`, `today`, `list_categories`, `delete_expense`, `notes_assistant`. (v2 used placeholders like `analyse_spending` and `get_advice`.)
- **Nominated account:** Member 1's n8n account and spreadsheet.
- **Tip turn is dropped** (R11, S-13 to S-15, F25). The Analyst keeps `over_by` (not `over_budget`).
- **Study notes and summaries added** (v0.5). **Upload forms, private/shared notes, duplicate hashes and access control added** (v0.6).
- **Built by M4 (v0.7):** five Notes workflows plus a test runner, student practice questions (opt-in, auto-checked), summaries on request, and a 59-case regression suite that passes. **Identity is still a prototype** (typed student ID turned into an opaque key). It needs M1, M4 and M5 together.
- **New agent rules R12 to R18** (PRD Section 8). **New open questions 25 to 28.**

---

## Rules that apply to everyone

- **Agree these first (this week):** the spending category list (exact names), the `txn_id` rule and whether the duplicate check is built, the page's hosting address and port, **how the hub learns who is signed in** (Open questions 20 and 26), the **publication rule for shared notes** (Q22) and **who may mark a document `source_checked`** (Q23, Q28). The nominated account is Member 1's (decided).
- **Category names must match exactly** across the `categories` tab, the `budgets` tab and the note titles (`Finance Notes: <Category>`, `Study Notes: <Topic>`). Uploads also use `study` and `other`.
- **Contracts:** spokes talk only through the contracts in PRD 11.1. Any change is agreed in the group chat **before** it is built. The Notes contract changed in v0.5, v0.6 and v0.7; read 11.1 again.
- **No secrets (N6, N12):** no API key, Google credential or token in the repo, report, slides, screenshots or chat. Name credentials, never paste them. Crop screenshots.
- **Data (N7):** made-up figures for finance seed data. Student uploads must be the uploader's own notes, with no other person's details and no copied slides. Remove test uploads before the eval runs; do the demo upload (S-16) after them. Delete the Pinecone index at the end of the module.
- **Privacy (N11, N13):** private note text never goes into Google Sheets, `agent_log` or screenshots. Test Notes with **two student accounts**, never one.
- **Freeze:** once the "before" eval run starts, stop changing documents and sample data. Fixed eval prompts are never edited (N8).
- **Test alone first:** every spoke works on its own with test input before it is merged.
- **After any import or merge (N17):** re-point every Run/Call Workflow node, re-select credentials and the spreadsheet, publish the sub-workflows.
- **Own words (N10):** report text, lesson sheets and the journal are written in your own words.
- **Ask early:** if you are blocked or behind, say so in the group chat the same day, so work can be reassigned openly.

---

# Member 1: Hub, identity wiring and merge

**You own:** the hub agent, the 7-tool wiring, the system message (R1 to R18), how the signed-in student reaches tool 7, and the merge on the nominated account.
**Report:** 1.3, 2.1, 2.3. **Presentation:** intro (0 to 4 min) and wrap-up (22 to 24 min).

### This week
1. Run or join the meeting that settles the shared agreements above.
2. Make sure the repo skeleton is merged and everyone has access.
3. Write the seven real tool names into the system message (list above).
4. Agree with M4 and M5 how the hub gets the student identity (Open questions 20, 26): tool 7 receives it in a **fixed** field (`ctx_owner_id`, or the prototype `ctx_student_id`) that the model can never set.

### Lesson 13
5. Hub settings: Tools Agent, baseline model options, window memory keyed to `sessionId` with **Context Window Length 30**, max iterations 5. Chat Trigger in Embedded Chat mode, Response Mode **When Last Node Finishes**.
6. Draft the system message: name every tool, forbid guessing a date, and forbid stating a number no tool returned **this turn**. Include R1 to R9.
7. Write the `notes_assistant` tool description (draft in the Member 1 guide): it says when finance is meant instead, and that `doc_title` is set **only** when one document is clearly named.
8. Add R10 (practice and topic questions), R12 (Coach versus notes), R13 (adding a document), R14 (summaries), R15 (access control), R16 (trust labels), R17 (spoke errors) and R18 (reply shape).
9. Check the `budget_advice` description does **not** claim "whether they are over budget" (E08 expects `summarise_spending`).
10. Update the Member 1 PRD with R1 to R18, the tool description and the identity field.

### Before Lesson 14
11. Merge everything on the nominated account: sub-workflow links set **By ID**, inputs refilled, every spoke published, credentials and spreadsheet re-selected (N17). Use the merge checklist in the Member 1 PRD and Section 2 of the Notes guide.
12. Confirm finance works through the hub with tool 7 **not yet connected**, so M2 can run the "before" eval.

### Lesson 14 (clinic)
13. Connect `notes_assistant` as tool 7 with M4, following `Member1-Notes-Spoke-Integration-Guide.md`. Confirm the hub shows **exactly 7 tools** and that `ctx_*` fields are fixed, not model-filled.
14. Run M4's test runner (`CA2 6`) and the two-student privacy test from the guide (Step C). If student B can see student A's notes, stop and fix the identity field.
15. Get S-8 (spending plus fee schedule in one turn) working from the page, with M3 and M4.
16. Join the combined-turn session with M2, M3 and M4 for report 2.4.

### Term break, week 1
17. After the "after" eval run, fix routing problems. Test E04, E05, E08, X4, X5, the Coach-versus-notes trap and the "summarise" trap (S-22).
18. After **any** prompt change, ask M2 to rerun the whole eval set, not just the failing message.
19. Check S-10 to S-12, S-19 to S-23 and S-33 route to `notes_assistant`, never to the Coach. Agree the reply-length exception for practice questions and summaries (Open question 19).
20. Test the spoke's error replies from the hub: no match, `no_summary`, `title_not_found`, and a service error (R5, R14, R17).

### Term break, week 2
21. Freeze the system message and tool description. Save an exact copy for report 2.3.
22. Write 1.3 (guardrails, including the privacy rules and the identity limitation), 2.1 (architecture diagram), 2.3 (**exact, unedited** tool description and system rules), and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
23. Prepare the intro (problem, S5, architecture) and the wrap-up (before vs after results, what we cut).
24. Join the full rehearsal. Check the submission list: report PDF, `.pptx`, final workflow JSON, repo by 23:59.

**Done when:** the hub shows exactly 7 tools; S-1 to S-12, S-19 to S-23 and S-33 behave as in PRD Section 3; the two-student privacy test passes; 1.3, 2.1, 2.3 written; Member 1 PRD updated.

---

# Member 2: Logger, Delete, Daily Digest, data tabs, evaluation

**You own:** Logger, Delete Expense, Daily Digest, the `transactions`, `categories` and `budgets` tabs with sample data, test questions with expected answers, and the eval.
**Report:** 2.2 (your rows), 2.4, 2.5 (your part), 3.1, 3.2. **Presentation:** logging, deleting and the digest row (4 to 8 min).

### This week
1. Agree the `txn_id` rule with the team. The baseline rule is **date + amount + merchant (slugged)**, for example `2026-09-01_4.50_koufu` (Open question 3). Weak spot: two purchases of the same amount on one day with no shop named get the same id; decide whether to add the category or note.
2. Agree the exact category list with M3 and M4.
3. Check the baseline column names against your Lesson 10 sheet before changing anything. `transactions`: `txn_id`, `date`, `amount`, `currency`, `category`, `merchant`, `note`, `source`, `logged_at`.

### Lesson 13
4. **Logger** (baseline exists): input `{ request_text, today }`; the date comes from `$now`, never the model. Output `{ status: "logged", txn_id, amount, category, date }` or `{ status: "rejected", reason }`. **Planned addition (F2):** look up the `txn_id` before the append and return `status: "duplicate"`; reject a blank or unreadable date. Agree what the reply says when a real second purchase has the same id. Test alone: normal entry, duplicate, missing amount, blank date.
5. **Delete Expense:** input `{ description, confirm_txn_id }`, two calls. First call (empty `confirm_txn_id`) deletes nothing and returns `confirm_required` with the txn_id; second call with that id deletes the row. `no_match`, `several` and `too_vague` delete nothing. Test all of them.
6. **Tabs:** keep baseline names and columns. Add one `school fees` row to `categories` and the matching row(s) to `budgets` (one per month), **and add `school fees` to the fixed category list in the Logger's extraction prompt** (F17). Every category that has a note needs a `budgets` row. Format `month` and `date` as plain text.
7. **Sample data (F23):** transactions in the month you will run the evals (so "this month" and "yesterday" work), including the Grab ride from yesterday (S-4), one duplicate, and one over-budget and one under-budget category.
8. Agree the fee schedule figures with M4 (instalment amount, due date, `school fees` category) so S-8 has a figure you can check.
9. **Daily Digest:** schedule trigger **once a day** (never every minute, N5) → Analyst → one row in `agent_log` with `session_id` = `daily-digest`. The workflow must be **published**.

### Before Lesson 14
10. Read M4's fee schedule, finance notes and study notes. For each document write 2 to 3 test questions with the correct answer, and one check that the summary covers the main points. You are the tester, not the author.
11. Write `eval/expected.md` **before** sending any message: expected tool(s) for E01 to E12, X1 to X5, and the extra tests (S-10 to S-12, S-19 to S-23, S-33, the Coach-versus-notes trap and the S-22 trap).
12. Run the **"before"** eval: merged finance build, tool 7 not connected, all 12 messages E01 to E12 in a new chat. E10 expects one `delete_expense` call that deletes nothing; E07, E11 and E12 expect no tool. E06 says six categories but there are now seven: record a note, never edit the fixed file.
13. Read the tools from the **execution**, not the reply. Screenshot each execution and record the results in `eval/`.

### Lesson 14, then term break week 1
14. Before the "after" run, remove only the rows E01 and E02 added. Then run the **"after"** eval: tool 7 connected, the fixed set again, plus X1 to X5 and the extra tests.
15. Help M4 run the **privacy tests** (PRD 9.6) with two student accounts: private note invisible to the other student, forged `owner_id` ignored, upload limits, duplicate upload. Record results in `eval/`.
16. Label every failure **prompt**, **tool** or **data**, with the cause, and hand each case to its owner. After any prompt change, rerun the whole set.
17. Run the combined-turn session with M1, M3 and M4 and take a screenshot of **one execution** that calls both `summarise_spending` and `notes_assistant`.

### Term break, week 2
18. Write 2.4, 3.1 (method), 3.2 (results matrix: ID, prompt, expected tools, actual tools, pass/fail), 2.2 (your rows), 2.5 (your part), and your row in Section 5. Write the failures from your own components for 3.4.
19. Give M5 a screenshot and the settings of the digest schedule for report 4.1.

### 3 days before the demo, then Lesson 17/18
20. Rehearse: log an expense, show a duplicate refusal, delete with confirmation, show the digest row.

**Done when:** Logger (with the duplicate check), Delete and Digest work alone and merged; all three data tabs filled; test questions written; `eval/expected.md` written before testing; before and after runs and privacy tests recorded with screenshots; 2.4, 3.1, 3.2 written.

---

# Member 3: Analyst, Coach, study notes, review and checking

**You own:** Analyst (code only, no language model, baseline unchanged), Coach, the finance accuracy review of the notes, half of the practice Q&A and summary spot-check (F22), and (proposed) writing the 2 study notes.
**Report:** 2.2 (your rows), 3.3. **Presentation:** Analyst and Coach (8 to 12 min).

### This week
1. Confirm with M1, M2 and M4 that the Analyst contract is **unchanged**. The baseline already returns `over_by` per category (above 0 means over budget, `null` means no budget); `over_budget` is not needed (F24, Open question 12).
2. Check the baseline `budgets` and Analyst logic against your Lesson 10 to 11 work.
3. Agree who writes the **2 study notes**, on which topics, and which study topic is left out on purpose (Open question 17). Pick topics that share little vocabulary with the finance notes.

### Lesson 13
4. **Analyst:** Sheets reads plus one Code node, **no model**. Input `{ month, category }` (an empty month throws). Output `{ month, currency, total, categories[{category, spent, budget, over_by}], rows_counted, duplicates_skipped, invalid_amounts_skipped }`. Repeats and unreadable amounts are skipped **and counted**. Test alone with M2's sample rows.
5. **Coach:** input `{ month, focus }`; it calls the Analyst itself and returns `{ month, advice, total }` with advice in **2 to 3 sentences**, using only figures the Analyst returned. No new numbers, and it never quotes notes (the Coach stays figures-only).
6. **Study notes (if assigned to you):** two markdown files titled exactly `Study Notes: <Topic>`, each with a short introduction, key points, key terms and one worked example. In **your own words** from what you learned, no copied slides or textbook text, a few hundred words. Give them to M4 to ingest. Ask the lecturer at the clinic whether a non-finance document is acceptable (Open question 15).
7. Make sure each spoke works alone with test input.

### Before Lesson 14
8. Support M1 in the merge. Check the Analyst and Coach still work through the hub.
9. Help M2 with the "before" eval for finance messages (S-2, S-3).

### Lesson 14, then term break week 1
10. Join the combined-turn session: S-8 needs your Analyst to return the `school fees` figure beside M4's fee schedule answer.
11. After the "after" eval, check finance messages for regressions (G4: finance scores the same or better). Fix problems in your spokes.
12. **Finance accuracy review:** read M4's finance notes and check the advice and key terms are correct and consistent with the budgets. Send corrections to M4.
13. **Write the checking criteria (short, one page):** what counts as a correct practice question and a correct summary (comes from the source text only, answer short and stated in the text, no outside fact, summary covers the main points and adds nothing). M4 and you both use it.
14. **Spot-check (F22), your half:** once M4 generates the team practice Q&A and stored summaries, check your half of the practice questions against their source chunks and your half of the summaries against whole notes. Report any question or bullet with a fact not in the source. M4 makes the final call. Never check only a note you wrote.
15. **Sample student practice questions (new in v0.7):** upload two test notes with "Generate practice questions" set to Yes. Read what was stored and list any question with a fact not in the note. Report to M4. (Students' questions are checked by code and a second model, not by a person, so this sample tells us how good that gate is.)

### Term break, week 2
16. Write 3.3 (before vs after table) from M2's results: fixed eval set passed, messages that called a tool when none was needed, extension messages passed.
17. Write 2.2 (your rows), the failures from your own components for 3.4, and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
18. Rehearse: ask for spending, show the Coach advice, show the Analyst figure beside a cited answer.

**Done when:** Analyst has no language model and its contract is unchanged; Coach uses only Analyst figures; finance review and your half of the spot-check done; the checking criteria written; study notes (if yours) delivered; 3.3 written.

---

# Member 4: Notes (Pinecone, ingestion, Notes spoke, documents)

**You own:** Pinecone index and namespaces, embeddings, the `documents` and `document_flags` tabs, the six CA2 workflows (student form, admin form, Prepare Document, Store Document, Notes spoke, test runner), hash duplicate checks, the practice quality gate, the share request and screening, the fee schedule and finance notes, half of the spot-check and the final call on it.
**Report:** 1.1, 1.2, 1.4. **Presentation:** refusal, live upload, cited answer, practice questions, summary, combined message (12 to 17 min).

Status key: ✅ built and tested by 14 Dec 2026; ⬜ still to do.

### This week
1. ✅ Embeddings model settled in the build: **1536 dimensions**, cosine. Confirm the model name in Config and record it (Open question 10).
2. ⬜ Agree the category list with M2 and M3, and which finance topic (for example investing) and which study topic are left out on purpose.
3. ✅ Pinecone account; key stored only as a named n8n credential. Re-check the free-plan limits on Pinecone's pricing page.
4. ⬜ Agree the fee schedule figures with M2 (instalment amount, due date, `school fees`).

### Lesson 13
5. ✅ **Index:** one index, cosine, namespaces `private_<owner_id>` and `shared`. Never one index per student.
6. ✅ **`documents` tab (22 columns):** `doc_id`, `title`, `doc_type`, `category`, `source`, `owner_id`, `visibility`, `trust_status`, `review_status`, `file_hash`, `content_hash`, `private_namespace`, `shared_namespace`, `version`, `shared_at`, `updated_at`, `chunk_count`, `practice_count`, `ingested_at`, `summary`, `full_summary`, `status`. **`document_flags` tab (9 columns):** `flag_id`, `doc_id`, `owner_id`, `flag_reason`, `flagged_at`, `review_status`, `reviewed_by`, `review_notes`, `reviewed_at`. The brief does not name the columns (Open question 14 answered).
7. ✅ **Fee schedule** written and ingested through the admin form into `shared`. The seed document `Fee_Schedule` is live.
8. ✅ **Ingestion:** student form and admin form call **Prepare Document** (validate, hash, dedupe, chunk, decide storage; writes nothing) then **Store Document** (embed, practice Q&A, upsert, registry **last**, cleanup on failure).
9. ✅ **Retrieval tested alone** with the runner `CA2 6`: 59 of 59 PASS on the team's data.
10. ✅ **Notes spoke (`CA2 5`):** `ask`, `list`, `summary`; registry-first access; no model call when nothing matches; practice and summary branches. Contract in PRD 11.1.
11. ⬜ **Tune the similarity threshold** (starts at 0.30) with 5 stored and 5 unstored questions, including the trap questions S-7, S-11 and E11. Too strict refuses valid questions; too loose lets answers drift.

### Before Lesson 14
12. ⬜ **Apply the answer-prompt edit:** in `CA2 5`, node **Build Answer Request**, make the `SYSTEM` line forbid claims that something "does not exist" (PRD 7.4 step 6). Rerun the fee-schedule cases.
13. ⬜ **Write the finance notes** (after the core `ask` path works): one file per spending category titled exactly `Finance Notes: <Category>`, with a short summary, key points, key terms and a **Tips** section. Your own words, a few hundred words, no overlap. Leave the agreed topics unstored. Study notes: M3 writes them (proposed); you ingest.
14. ⬜ **Ingest the seed notes** through the **admin form** (they go to `shared`). Use the practice and summary options for team notes. Hand the files to M2 (test questions) and M3 (finance review).
15. ⬜ **Clean-up:** delete the old `notes` namespace vectors and remove (or mark `removed`) the old registry rows that have no `owner_id`.
16. ⬜ **Check-in before Lesson 14:** if you are behind, hand the notes writing to M3 rather than cutting the core.

### Lesson 14, then term break week 1
17. ✅ **Practice questions with the quality gate:** per chunk from that chunk only, a code check, then a second model that must say `supported`; students are opt-in, capped at 12 chunks, private copy only. ⬜ Generate the **team** practice questions for the seed notes.
18. ⬜ **Spot-check (F22):** check your half of the generated team practice questions against their source chunks and your half of the stored summaries against whole notes, collect M3's half, and make the final call **before the "after" eval run**. Use M3's checking criteria. Record the result in `eval/`.
19. ⬜ **Connect tool 7 with M1** using `Member1-Notes-Spoke-Integration-Guide.md`. Get S-8 working from the page with M1 and M3.
20. ⬜ **Run `CA2 6`** again after the merge on the nominated account (re-edit the four test student IDs in its Load Tests node if your data changed). No FAIL rows.
21. ⬜ **Privacy and upload tests with M2/M5** (PRD 9.6, S-16 to S-18, S-24, S-25, S-31, S-32): two accounts, forged `owner_id`/namespace, `.MD` uppercase, 50 KB, 20,000 characters, 60 chunks, invalid UTF-8, duplicate file, identical private notes by two students.
22. ⬜ **Real identity (F28, Q20, Q26):** work with M1 and M5 so `ctx_owner_id` comes from a verified session and the upload form derives the same key. Only two small blocks change: **Validate Upload** (CA2 3) and **Read Input** (CA2 5).
23. ⬜ **Sharing and management (optional, drop at the cutoff):** once the team picks a publication rule (Q22), build a "Manage Documents" workflow for unshare, delete, report and the admin queue (F37, F38, S-26 to S-30), with M5's UI. Today only the share request and the screening switch (`auto_publish_shared`, off by default) exist.
24. ⬜ **Fix failures** from your spoke after the "after" eval, labelling each prompt, tool or data. Rerun the whole set after any change.

### Term break, week 2
25. ⬜ Write 1.1 (extension summary with example input and output), 1.2 (`documents` columns, types, examples, plus `document_flags`), 1.4 (why "a tool, with retrieval" over other patterns), the failures from your own component for 3.4, and your row in Section 5. State the **prototype identity limitation** honestly in the limits section (3.5).

### 3 days before the demo, then Lesson 17/18
26. ⬜ **Demo checklist:** if you ever fall back to the in-memory store, re-ingest everything first. Remove test uploads before the eval runs; do the live upload (S-16) after them.
27. ⬜ Rehearse: a cited answer, a topic-scoped question, practice questions, a summary, a refusal, the upload form and the combined message.
28. ⬜ **At the end of the module:** delete the Pinecone index and the uploaded data (N7).

**Done when:** index holds the fee schedule, notes and practice Q&A with no duplicates after re-ingestion; `documents` has one row per document with all 22 columns; S-5, S-6, S-7, S-10 to S-12, S-19 to S-23 and S-33 behave as in PRD Section 3; `CA2 6` passes on the nominated account; privacy tests recorded; spot-check recorded; 1.1, 1.2, 1.4 written.

---

# Member 5: Chat page, login and session, deployment, turn log, repo

**You own:** the chat page and its login/session, the **Add document** link, allowed origin, turn log branch, `agent_log`, repo hygiene, and (with M4) the sharing and management controls if they are kept.
**Report:** 4.1, 4.2, 4.3. **Presentation:** live deployment demo (17 to 22 min).

### This week
1. Check the repo skeleton and README folder layout (`site/`, `workflows/final/`, `eval/`).
2. Decide where the page is hosted and write down the **exact address**: scheme, host and port, no trailing slash (Open question 6). For the demo laptop it is usually `http://localhost:8080` (use 8090 if 8080 is taken).
3. Agree with M1 and M4 the login approach (Open questions 20, 26): what identifies a student, how that value reaches the chat session (for the prototype, as chat widget metadata) and how the upload form gets the same value.

### Lesson 13
4. **`agent_log` tab:** the baseline columns are `timestamp`, `session_id`, `user_message`, `tool_called`, `status`, `latency_ms`. Check the tab matches before changing anything.
5. **Chat page:** `site/index.html` embedding the n8n chat widget pointed at the hub's public chat URL, with a login/session. Include an **Add document** link that opens the student upload form in a new tab (R13).
6. **Allowed origin:** set it to that exact address, **never `*`** (N4). Publish the hub again after changing it. Remember the chat trigger URL must not be a way around the login.
7. **Turn log branch:** a branch off the Chat Trigger, **parallel to the agent, never after it** (N3). Place it **above** the agent on the canvas, set its On Error to Continue, and check the page still shows the agent's answer. `tool_called` and `latency_ms` stay empty on this branch.

### Before Lesson 14
8. After M1's merge, publish the hub with the public chat trigger.
9. Send S-2 from the page. Check the execution and that one `agent_log` row was written per turn.
10. Search every export for keys or tokens **before every push** (N6, N12). Crop screenshots.

### Lesson 14, then term break week 1
11. **Identity wiring with M1 and M4:** the page passes the signed-in student's value to the chat session; check with two accounts that each student sees only their own notes. Tell the team honestly if the value is still only a typed ID.
12. **Management controls (optional, only after core `ask` and private upload are stable, drop at the cutoff):** links or buttons for a student to unshare, delete or report their own documents, and an admin view of flagged shared items only (F38). M4 builds the workflow; you build the UI.
13. Run the five failure cases from the page (PRD 9.4) and record each with a screenshot:
    1. Normal question (S-2).
    2. Workflow switched off: unpublish the hub, send S-2, record the widget's error, publish it again.
    3. Origin not allowed: serve the same page on another port; the widget shows no text box; copy the red console line.
    4. Tool the agent doesn't have: "Book me a flight to Bangkok".
    5. Empty or whitespace message.
14. Measure response time (PRD 9.5): **cold** = first message after at least 10 minutes idle; **warm** = the next message straight after. Use a stopwatch from send to first reply, plus the n8n execution duration. Three tries each, report the median.

### Term break, week 2
15. Export the final workflow JSON from the nominated account into `workflows/final/`: the hub, all spokes and the six CA2 workflows. Check it has no secrets. Check `site/` files are in the repo.
16. Get the digest schedule settings and screenshot from M2 for 4.1.
17. Write 4.1 (page URL, allowed origin, daily schedule configuration, UI screenshot), 4.2 (five failure tests), 4.3 (latency table), the failures from your own components for 3.4, and your row in Section 5.

### 3 days before the demo, then Lesson 17/18
18. Make the **backup recording** of a full run.
19. On demo day: have the page already open and warmed up. Tell the audience up front that the first turn is slow. Show at least one refusal.
20. Check the repo is final by 23:59: workflows, site files, no secrets.

**Done when:** the page answers from its own origin and requires a login; one log row per turn; the identity value reaches the hub; five failure cases and cold/warm times recorded; final JSON and site files in the repo with no secrets; 4.1, 4.2, 4.3 written.

---

# Items to settle as a team (not yet decided)

| # | Question | Owner to drive it |
|---|---|---|
| 20, 26 | Real login: what identifies a student, and how the hub and the upload form get the same verified value. Today it is a typed-ID prototype | M1, M4, M5 |
| 21 | Is finance per student or one shared demo dataset? If shared, how is access restricted when more than one student can sign in? | M1, M2 |
| 22 | Publish clean shared notes automatically after screening, or keep share requests pending until an admin decides? (The switch exists and is off.) | Team, M4 builds |
| 23, 28 | Who may mark a document `source_checked`, and against which authoritative source? Until then every label reads `unverified` | Team |
| 25 | Do the team and the lecturer accept student practice questions and on-request summaries with automatic checks but no human review? | Team, lecturer |
| 27 | Add a ~20-second cache of the `documents` registry if load grows? | M4 |
| 3 | `txn_id` rule: add the category or note? Duplicate check built? | M2 |
| 6 | Hosting address and port for the demo | M5 |
| 8 | Do we also want fresh practice questions at ask time, or only the stored bank? Decide after the core is stable | Team |
| 10 | Record the embeddings model name (index dimension is 1536) | M4 |
| 15, 17 | Ask the lecturer about non-finance documents; who writes the study notes and which topic is left out | M3, M4 |
| 19 | Exact wording of the reply-length exception for practice questions and summaries | M1 |
| 24 | Near-duplicate checks: future enhancement unless time allows | M4 |

Resolved since v2 (no longer open): tool names (Q1), nominated account (Q2), Pinecone (Q4), `school fees` category (Q5), `over_budget` (Q12 is not needed), tip turn (dropped), brief column names (Q14), study notes (agreed), upload form and summaries (built).
