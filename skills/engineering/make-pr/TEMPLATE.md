# PR body

## Structure

Use these sections in this order. Leave out an optional section when it has nothing to teach the reviewer.

````md
## Context

<Optional.>

## Problem

## Before and after

## Verification
````

### Context (optional)

Include it when a reviewer needs background to follow the problem: an unfamiliar flow, a domain concept, or this PR's place in a stack. Teach it with a small diagram or example, plus a sentence or two. For a stack, link the neighbouring PRs and say what each one does.

### Problem

Say who is affected, what happens to them today, and what it costs. Use a concrete example, and a metric if a real one exists. End with one sentence that says what this PR does about it, and `Closes #<issue>` if there is one.

### Before and after

Give each observable change its own visual, most important first. Show the interface the reader meets (payload, screen, function signature) before the internal logic. Cut each visual down to the part that changed, with enough around it to place it.

| What changed | Visual |
| --- | --- |
| Payload, schema, config, signature, short logic | `diff` block |
| UI | Before and after screenshots, side by side |
| Rules, permissions, behaviour by case | Table: case, before, after |
| Request flow, state changes, module structure | Mermaid diagram of before and of after |
| Performance | Table: metric, before, after, change |

Breaking changes, known problems, new env vars, feature flags, migrations and deploy steps go here too, because the reviewer must know them before merging.

**Rationale (optional).** Add it under the change it explains, when a reviewer would reasonably ask "why this way?". Use a sentence or two. Use a table when real alternatives were compared, and put long examples in `<details>`.

### Verification

Prove that the change works. Give each scenario a heading that states the result as a fact, such as "Retries keep the column names from submission time". Under it, put the evidence and the least setup needed to read it. Order the scenarios by how much they matter to the decision to merge.

Start with one or two sentences on how the evidence was captured: the base and head commits, the environment, and what was not exercised.

**When Before and after is already the evidence.** If its visuals were captured from real runs (screenshots, benchmark results, actual output), say so there and do not repeat them. Verification then covers only what they do not show: edge cases, compatibility, failure paths. If nothing remains, leave Verification out and put the capture details in Before and after. If its visuals are illustrative or show code, Verification must carry the captured evidence.

Keep the main scenarios visible. Fold secondary cases into `<details>` with a summary that states the result. If a reviewer may want the raw log, fold it under the readable version, never in place of it.

## Writing rules

- Use the exact terms from the code, UI and issue. Use one term for one thing throughout. If the code says `subFields`, write `subFields`, not "column metadata map".
- Where no such term exists, use a common word that the team already knows. Do not coin a label. Explain a term the reviewer may not know in a few words at first use.
- Be specific: name the thing, who or what acts on it, and the case it applies to. Write "Instructions `make-pr` gives Claude for writing a PR body", not "Rules for writing it".
- Make every heading, table header and caption clear on its own, because reviewers skim and jump between them. Replace "it", "this" and "the change" there with the name of the thing.
- Write in the style of ASD-STE100 Simplified Technical English: active voice, simple tenses, common words, one idea per sentence, about 20 words at most.
- Keep a paragraph to three sentences. Use a list or table for anything longer.
- Name the actor and the effect: "The SDK copies `subFields` into the response", not "Support for enriched responses was added".
- State facts and numbers. Cut words that only praise or reassure, such as "robust", "seamless" and "comprehensive".
- Mention files only when the reviewer needs one to follow the change. GitHub already lists them.

## Visual rules

- Label every visual with what it shows, such as `data.formFields.tableId` or "Submission page, payment failed".
- Use the same input for before and after, so that the only difference is the change.
- Mark illustrative values as illustrative. Mark shortened output with `...`.
- Keep a Mermaid diagram to about 10 nodes. Quote labels, and escape `&` as `&amp;`.

## Examples

### Payload change

Shortened from [FormSG #10344](https://github.com/opengovsg/FormSG/pull/10344).

````md
## Problem

V4 webhooks contain table answers and column IDs, but no column names. A consumer can read `"Alice"`, but cannot tell from the payload that it belongs to the `"Name"` column.

Consumers must keep their own mapping or fetch the current form definition. If a column was renamed after submission, the current definition has the wrong name.

This PR adds table column names to V4 webhook metadata, using the form definition saved with the submission.

## Before and after

Each table in `data.formFields` now has `subFields`, keyed by column ID. The IDs are illustrative.

```diff
 {
-  "question": "Household members"
+  "question": "Household members",
+  "subFields": {
+    "nameColumnId": { "question": "Name" },
+    "ageColumnId": { "question": "Age" }
+  }
 }
```

A consumer uses the same column ID to read the name and the answer:

```js
table.subFields?.nameColumnId?.question // "Name"
table.answer.rowId.value.nameColumnId   // "Alice"
```

**Why an object for each column?** We can add properties later without breaking consumers that read `question`.

## Verification

The outputs come from local runs of the same sample on the base (`091d8a17c`) and head (`20479aefe`). The runs did not send HTTP requests or use S3.

### Retries keep the column names from submission time

The column was renamed from `Name` to `Full name` after submission. The retry payload still contains `Name`.

<diff of `data.formFields.tableId`, base against head>

### The SDK still decrypts V4 payloads without `subFields`

<decrypted output, identical on base and head>
````

### Permission change

Shortened from a test run on [FormSG #10002](https://github.com/opengovsg/FormSG/pull/10002). The table is real output, so Verification does not repeat it.

````md
### The backend accepts a Children answer only in step 1 of a MyInfo form with `mrf-children` on

Each row submits the same valid child to `validateMultirespondentSubmission`, on the base (`d3d1f55`) and head (`889f02b`).

| Step | Form login | `mrf-children` | Before | After |
| --- | --- | --- | --- | --- |
| 1 | MyInfo | On | 400 | **Accepted** |
| 1 | MyInfo | Off | 400 | 400 |
| 1 | Singpass without MyInfo | On | 400 | 400 |

### Keep `mrf-children` off until #10006 is merged

Step 2 returns 400 if step 1 has a Children answer. #10006 fixes this.
````

### UI change

Here the screenshots are the evidence, so Verification covers only the remaining states.

````md
## Before and after

Captured locally on the base (`<sha>`) and head (`<sha>`) with the same test form.

| | Before | After |
| --- | --- | --- |
| Upload fails | <img src="<url>" width="400" alt="Success message after a failed upload"> | <img src="<url>" width="400" alt="Error message below the file field"> |

## Verification

| State | Result |
| --- | --- |
| Retry succeeds | <img src="<url>" width="400" alt="Uploaded file with no error message"> |
| Mobile, long file name | <img src="<url>" width="250" alt="Long file name wraps inside the field"> |
````
