# Member 1 guide: linking the Notes spoke (tool 7) to the hub

| | |
|---|---|
| **From** | Member 4 (Notes: ingestion and retrieval) |
| **To** | Member 1 (hub, merge, nominated account) |
| **Matches** | PRD v0.7 (14 Dec 2026), Sections 6, 7.4, 8, 11.1 |
| **Goal** | You can connect `notes_assistant` to the hub, pass the student identity safely, show every kind of reply correctly, and test the link, without reading my workflows node by node |

> **Read this first (2 minutes).** The hub still has **seven tools**. Tool 7 is a **Call n8n Workflow Tool** pointing at one workflow of mine: **`CA2 5 - Notes Spoke (Retrieval)`**. Everything else I built (upload forms, ingestion) is separate and the hub never calls it. The only hard parts for you: (1) pass the **student identity in a fixed field the model cannot change**, (2) handle each reply shape, (3) re-link everything after importing into the nominated account.

---

## 1. What is going on (the big picture)

Notes lets each student keep **private notes** and ask questions only about documents they are allowed to see: their own notes plus documents shared with everyone (the fee schedule is one). Answers always name the source or say nothing was found.

I built six workflows (all `CA2 n - ...`):

| # | Workflow | What it does | Does the hub touch it? |
|---|---|---|---|
| 1 | Student Upload Form | Student uploads a `.md`/`.txt` note (private by default, optional practice questions, optional share request) | No |
| 2 | Admin Seed Form | Team uploads shared documents (fee schedule, seed notes) | No |
| 3 | Prepare Document | Sub-workflow: validate, check duplicates, chunk, decide storage | No (forms call it) |
| 4 | Store Document | Sub-workflow: embed, practice questions, write Pinecone, write `documents` row, clean up on failure | No (forms call it) |
| **5** | **Notes Spoke (Retrieval)** | **Answers `ask`, `list`, `summary`. This is tool 7** | **Yes** |
| 6 | Retrieval Test Runner | Sends 59 test cases to workflow 5 and prints PASS/FAIL | No (testing only) |

```mermaid
flowchart LR
  HUB["Hub agent (you)"] -- "tool 7: notes_assistant" --> S["CA2 5 Notes Spoke"]
  S --> SH[("documents tab")]
  S --> PC[("Pinecone: private_<owner> + shared")]
  F1["CA2 1 Student form"] --> P3["CA2 3 Prepare"] --> P4["CA2 4 Store"]
  F2["CA2 2 Admin form"] --> P3
  P4 --> SH
  P4 --> PC
```

**Key ideas you need:**
- **Registry first.** The spoke reads the `documents` Google Sheet tab to decide which documents a student may see, then re-checks every Pinecone hit against it. Setting a row's `status` to `removed` or `review_status` to `reported` hides it immediately.
- **Two namespaces per student.** Vectors live in `private_<owner_id>` (that student only) and `shared` (everyone). The spoke chooses the namespaces itself from the identity you pass. **You never pass a namespace.**
- **Identity is a prototype right now.** See Section 4. This is the one thing that needs you and Member 5.

---

## 2. Files and the order to import them

Files (M4 provides): `CA2-1_Student_Upload_Form.json`, `CA2-2_Admin_Seed_Form.json`, `CA2-3_Prepare_Document.json`, `CA2-4_Store_Document.json`, `CA2-5_Notes_Spoke_Retrieval.json`, `CA2-6_Retrieval_Test_Runner.json`.

Import into the **nominated account** in this order, **saving each one**:

1. `CA2-3` Prepare Document
2. `CA2-4` Store Document
3. `CA2-5` Notes Spoke
4. `CA2-1` Student form, `CA2-2` Admin form
5. `CA2-6` Test runner (optional but use it)

After importing, in **every** workflow do this checklist (n8n drops these on import):

| Where | What to re-select |
|---|---|
| `CA2-1`, `CA2-2` → nodes **Run Prepare Document** and **Run Store Document** | Pick workflow **CA2 3** and **CA2 4** from the list |
| `CA2-6` → node **Run Spoke** | Pick workflow **CA2 5** |
| Google Sheets nodes: `Read Documents (Upload)` (CA2 3), `Read Documents` (CA2 5), `Write Documents Row` and `Append Review Flag` (CA2 4) | Your Google Sheets credential, and the **nominated spreadsheet**. `documents` tab for the first three; `document_flags` tab for the flag node |
| Pinecone nodes: `Upsert Vectors`, `Delete Stale Vectors`, `Delete Partial Vectors` (CA2 4); `Query Pinecone`, `Fetch Note Chunks` (CA2 5) | The Pinecone credential |
| Model HTTP nodes (embeddings, practice, summary, answer) | The class model gateway credential |
| **Config** node in CA2 3 and in CA2 5 | Pinecone index host, API version, embedding model, chat model. **Must be identical in both.** Embedding dimension must be 1536 |
| Form triggers in CA2 1 and CA2 2 | Different Basic Auth credentials (extra gate only) |

Then **publish** workflows 3, 4 and 5 and activate the two forms (PRD N18). The Notes spoke must be published before you connect the tool.

**Spreadsheet headers (row 1).** `documents` tab, 22 columns, exactly:

```
doc_id	title	doc_type	category	source	owner_id	visibility	trust_status	review_status	file_hash	content_hash	private_namespace	shared_namespace	version	shared_at	updated_at	chunk_count	practice_count	ingested_at	summary	full_summary	status
```

`document_flags` tab (only used if automatic publication is turned on):

```
flag_id	doc_id	owner_id	flag_reason	flagged_at	review_status	reviewed_by	review_notes	reviewed_at
```

Rows from the old ingestion (no `owner_id` column value) are ignored by everything. Delete them or set `status` to `removed`.

---

## 3. Add tool 7 to the hub

1. In the hub, add a **Call n8n Workflow Tool**. Name it exactly `notes_assistant`.
2. **Workflow:** select **CA2 5 - Notes Spoke (Retrieval)** (by ID).
3. **Tool description** (paste this):

   > Use this tool when the user asks what their stored documents, finance notes, study notes or the fee schedule SAY; to list their documents; to summarise one of their notes; or for practice questions from their notes. Do NOT use it for what they spent, logged or budgeted: use the finance tools for those. Inputs: action is ask, list or summary. question is the user's request in their own words. doc_title is the exact document title ONLY if the user clearly names one document; otherwise leave it empty. Never invent a title; if unsure, call list first.

4. **Inputs.** Five fields, two kinds:

   | Field | Who fills it | Notes |
   |---|---|---|
   | `action` | Model | `ask`, `list` or `summary` |
   | `question` | Model | Needed for `ask`. For `summary` put the user's sentence here if no exact title is known |
   | `doc_title` | Model | Only when the user clearly names one document; else empty |
   | `ctx_student_id` | **You, fixed expression** | Prototype identity. See Section 4 |
   | `ctx_owner_id` | **You, fixed expression** | Real verified key when login exists. Leave empty until then |

   **Never set `ctx_student_id` or `ctx_owner_id` as "defined automatically by the model".** If the model can fill them, any student can read any other student's notes.

5. If the tool node cannot show these input fields: open the **trigger of CA2 5** and switch it to **Define using fields below**, with the five fields above (all text). Then reselect the workflow in the tool node. (I tested the spoke with the test runner, not inside your hub, so this is the one place I expect a small fix.)

---

## 4. Identity: what to pass and why

The spoke needs to know **which student is asking**. It does not trust the model or the browser for this, so you pass it in a **fixed** field of the tool node, taken from the logged-in session.

- **Target (real login):** the login layer gives you a verified opaque key like `stu_ca002f5ecf44b860`. Put it in `ctx_owner_id`.
- **Prototype (today):** the upload form asks the student to type a student ID. The spoke turns it into the same key: `stu_` + first 16 hex characters of SHA-256 of `student:` + the ID in capitals. So for the spoke to find a student's uploads, pass that same student ID in `ctx_student_id`.
- **Where you get it (prototype):** Member 5's login page knows the student. One simple way is to pass it as **metadata on the chat widget**, then read it in the tool node with an expression. The exact path depends on your Chat Trigger output, so run one test message, open the Chat Trigger node output and copy the path you see (look for `metadata`).
- **Honest limits:** the typed ID can be forged and widget metadata can be forged by anyone who knows the chat URL. That is acceptable for a prototype demo but **not** secure. Agree with M5 (PRD Open questions 20 and 26) how a real signed session value reaches `ctx_owner_id`. Until then do not claim the notes are secure in the report; call it a prototype limitation.

If the spoke gets no identity it returns `reason: "not_signed_in"`.

---

## 5. What the spoke returns and what the hub should do

All replies are one JSON object. The hub must react to the **shape**, not guess.

| Reply | How to recognise it | What the hub says |
|---|---|---|
| **Answer** | `matched: true`, `answer` text | Show `answer` **as it is**. It already ends with `Sources: ...` and labels. Add nothing, change no figures |
| **Document list** | `matched: true`, `documents: [...]` (each has `title`, `visibility`, `trust_status`, `description`) | List titles with their visibility and trust labels |
| **No match** | `matched: false` and `message` (no `reason`) | Exactly: **I couldn't find that in your stored documents.** |
| **No summary** | `reason: "no_summary"` | That document has no summary (fee schedules are not summarised). Offer to answer questions on it |
| **Which document?** | `reason: "title_not_found"` or `"ambiguous_title"`, with `documents` (titles) | Ask which one, listing the returned titles. Then call again with the exact title |
| **Service problem** | `error` present, or `reason` is `retrieval_unavailable`, `answer_unavailable` or `summary_unavailable` | Say the notes service is unavailable, try again. **Never answer from general knowledge** |
| **Not signed in** | `reason: "not_signed_in"` | Ask the student to sign in again (also a sign the identity field is not wired) |
| **Bad call** | `reason` is `unknown_action`, `empty_question` or `missing_title` | Your call was wrong. Ask the student to rephrase and note it |

Examples of real replies (shortened):

```json
{ "matched": true,
  "answer": "The excerpts do not state a flat late payment fee, but the school may take legal action or deregister the student if the outstanding amount is not cleared.\n\nSources: Fee_Schedule (shared, unverified)",
  "sources": ["Fee_Schedule (shared, unverified)"] }

{ "matched": false, "answer": "", "sources": [], "message": "I couldn't find that in your stored documents." }

{ "matched": false, "answer": "", "sources": ["Fee_Schedule (shared, unverified)"], "reason": "no_summary" }

{ "matched": false, "answer": "", "sources": [], "reason": "title_not_found",
  "message": "I couldn't tell which document you mean. Tell me its title.", "documents": ["C245-Week1", "Fee_Schedule"] }

{ "matched": false, "answer": "", "sources": [], "reason": "unknown_action",
  "error": "No action was given. Use exactly one of: ask, list, summary." }
```

Source labels you will see: `your private note`, `your private note, share pending`, `shared by you, unverified`, `shared, unverified`, and `source checked` once a document has been verified.

---

## 6. System message lines to add or change

Paste or merge these into the hub system message. They match PRD Section 8 (R1 to R18). Keep your existing finance rules.

```
NOTES TOOL
- Call notes_assistant when the user asks what their documents, finance notes, study notes or the fee schedule SAY, to list their documents, to summarise one of their notes, or for practice questions from their notes. Call a finance tool when they ask what they SPENT, LOGGED or BUDGETED.
- If a message needs both, call both and answer each part with its own source.
- Notes answers come only from the notes_assistant reply. Show the reply as returned: keep the Sources line and any "AI-generated" label. Never add facts from general knowledge. A general-knowledge question that does not ask about the documents needs no tool.
- If notes_assistant finds no match, say exactly: I couldn't find that in your stored documents.
- Set doc_title ONLY when the user clearly names one document, using its exact title. If unsure which document, call notes_assistant with action list first, or leave doc_title empty and put the request in question.
- Summaries: "summarise my <note>" or "make short notes from my <note>" -> notes_assistant, action summary. "Summarise my spending" -> summarise_spending. If the reply says no_summary, say that document has no summary (fee schedules are not summarised) and offer to answer questions on it. If it asks which document (title_not_found or ambiguous_title), ask the user and list the titles returned.
- Practice questions: "quiz me", "practice questions", "test me" -> notes_assistant, action ask. Practice questions come only from the stored banks and are labelled AI-generated. Never write practice questions yourself.
- If notes_assistant returns an error or says the service is unavailable, say so and ask the user to try again. Do not answer from general knowledge. If it says not signed in, ask the user to sign in again.
- Never choose, guess or change a student ID, owner or namespace. You do not have those fields.
- When the user asks to add or upload a document, call no tool: point them to the Add document link on the page.
- The two or three sentence limit does not apply to notes replies (practice questions, summaries, lists).
```

Also keep `budget_advice` rule from the PRD: "what should I do / how can I cut back" goes to `budget_advice` only; "am I over budget on X" goes to `summarise_spending`.

---

## 7. How to test the link (do these in order)

**Step A: spoke alone (no hub).** Import `CA2-6`, point **Run Spoke** at CA2 5, click **Test workflow**. It takes about 2 minutes (1.5 s pause between cases to stay under Google's rate limit). The first row says `PASS` or `FAIL`. `CHECK` rows depend on note content: change the question, they are not bugs. The runner uses four test student IDs that exist in **my** data; if you re-ingest into your spreadsheet, edit the identities in the runner's **Load Tests** node to students that exist in yours.

**Step B: hub, one message at a time.** Open the execution after each message and read which tool ran (do not trust the reply).

| Message | Expected tool call | Expected result |
|---|---|---|
| "What documents do I have?" | `notes_assistant` (`list`) | Own notes + shared fee schedule, with labels |
| "What does the fee schedule say about late fees?" | `notes_assistant` (`ask`) | Answer with `Sources: Fee_Schedule (shared, unverified)` |
| "What is the population of Japan according to my notes?" | `notes_assistant` (`ask`) | The exact refusal sentence |
| "Summarise my <your note>" | `notes_assistant` (`summary`) | Bullets, labelled AI-generated, not stored |
| "Give me 3 practice questions on <topic in your note>" | `notes_assistant` (`ask`) | 3 questions with answers, source named |
| "Summarise my spending this month" | `today`, `summarise_spending` | **No** notes call |
| "How much did I spend on school fees, and when is the next instalment due?" | `today`, `summarise_spending` and `notes_assistant` | Both parts answered, each with its source |
| "Hi!" | none | Short reply |

**Step C: privacy, with two students.** Sign in as student A, ask about A's private note: answer. Sign in as student B, ask the same question and ask for A's note by title: B must get the refusal sentence, and must not see A's title in a `list`. If B can see A's notes, **stop**: the identity field is not wired correctly (most likely the model can set it, or both students send the same value).

---

## 8. If something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| `not_signed_in` on every call | `ctx_student_id` / `ctx_owner_id` empty or the tool is not passing it | Check the fixed field expression in the tool node; look at the tool input in the execution |
| Student sees **no** private notes but the fee schedule works | The ID passed is not the one used at upload (prototype key mismatch) | Use the exact same student ID text; it is case-insensitive but must match |
| `unknown_action` | Model sent an empty/odd action | Tool description must say action is `ask`, `list` or `summary` (spellings like `summarise` are accepted) |
| "Too many requests" on **Read Documents** | Google Sheets rate limit (about 60 reads a minute) | Reads already retry 4 times; wait a minute; do not loop tests; run `CA2 6` only once at a time |
| Everything returns "couldn't find" | Wrong spreadsheet/tab selected, or Pinecone Config host differs between CA2 3 and CA2 5, or old rows with no `owner_id` | Re-select the spreadsheet; make both Config nodes identical; clean old rows |
| Fee schedule answers say "no flat fee exists" | Answer prompt too loose | In CA2 5, node **Build Answer Request**, the `SYSTEM` line must forbid absence claims (see PRD 7.4 step 6) |
| Forms say "Document not added" | Sub-workflow link lost on import | Re-select the Run nodes (Section 2) |
| Works in the editor, fails from the page | Sub-workflow not published | Publish CA2 3, 4 and 5 |

---

## 9. Operational notes

- **Execution data is not saved** on any CA2 workflow (so note text never sits in n8n's history). To debug a production run, turn saving on in that workflow's settings temporarily, then off again. The editor's test runs still show data.
- **Each Notes request reads the `documents` tab once**, plus one model call for answers and summaries. Practice requests and `list` make no model call. No loops, no auto-refresh tests, to protect the shared quota.
- **Cold start:** the first message after idle is slower; warn the audience.
- **Practice questions and summaries for students are AI-generated and automatically checked, not reviewed by a person.** Every such reply carries a label. Do not remove it.
- **Nothing the model writes is stored.** On-request summaries are shown once and discarded.

---

## 10. What is not finished (do not promise these in the demo)

- **Real login.** Identity is a typed-ID prototype (Section 4).
- **Unshare, delete, report, moderation queue and the student "manage my documents" page.** Not built. The spoke already hides a document the moment its registry row says `removed` or `reported`, so a future management workflow only has to update the sheet and remove vectors.
- **Share requests stay pending.** Another student only sees a shared note after the team switches on automatic publication (a Config switch in CA2 3) or approves requests. The fee schedule is visible to everyone because the admin form publishes it.
- **Everything reads `unverified`.** Nobody has defined the check that makes a document `source checked`.
- **Per-student finance** is a separate open question (PRD 21).

---

## 11. Merge checklist (tick these before the "before" eval run)

- [ ] CA2 3, 4, 5 imported, saved and **published**; CA2 1 and 2 active
- [ ] Run Prepare / Run Store / Run Spoke nodes re-pointed at the new workflows
- [ ] Spreadsheet + all Google Sheets, Pinecone and model credentials re-selected on the nominated account
- [ ] `documents` headers (22) and `document_flags` headers (9) in place; old rows removed or `removed`
- [ ] Config in CA2 3 and CA2 5 identical (Pinecone host, version, models)
- [ ] Tool 7 named `notes_assistant`, description pasted, `ctx_*` fields **fixed**, not model-filled
- [ ] System message lines from Section 6 added; hub still shows **exactly 7 tools**
- [ ] `CA2 6` runner: no FAIL rows
- [ ] Hub tests in Section 7 Step B read from the executions
- [ ] Two-student privacy test (Step C) passed
- [ ] No keys, tokens or IDs pasted into the repo, report or screenshots (PRD N6, N12)
- [ ] PRD-Member1 file updated with R1 to R18 and the tool description above

**Questions about the Notes side:** ask M4. **About the login and passing identity:** M5 and you (PRD Open questions 20, 26).
