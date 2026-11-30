# Research in, Notion out

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

## Core path

1. Complete **Step 1: Create Notion Database**.
2. Complete **Step 2: Create n8n Workflow Structure**.
3. Complete **Step 3: Configure Webhook Node**.
4. Complete **Step 4: Extract Paper ID**.
5. Complete **Step 5: Fetch Paper from arXiv API**.
6. Complete **Step 6: Parse XML Response**.
7. Complete **Step 7: Summarize with OpenAI**.

> **Work requirement:** The tips provide guidance and partial templates. They do not provide the complete solution. You must do the work, run the checks, and explain your own result.

## Learning Goal

You will build one Personal Productivity Tool - arXiv Research Summarizer (n8n + Notion) workflow path and prove data moves from input to output correctly.

## Working Context

This lab turns a manual handoff into a small automated workflow.
You define one input, one transformation, and one output a reviewer can inspect.
Avoid broad automation. Prove the critical path first.

## Proof of Learning

Submit one `lab_proof.md` with the workflow export or configuration, one execution trace, one input payload, and one output record.

## Pseudocode

<details>
<summary>Show code for this step (text)</summary>

```text
INPUT: source event, message, ticket, or payload
DECIDE: required fields, routing rule, and destination
BUILD: trigger -> transform -> action
VERIFY: inspect one successful run and output artifact
EXPLAIN: justify the mapping and operational risk
```

</details>

## Prompt Discipline

Use AI for review, debugging, or critique. Do not ask it to produce the final artifact or final answer.

<details>
<summary>Show code for this step (text)</summary>

```text
Role: Workflow reviewer
Task: Challenge my event-flow plan before I build or submit.
Inputs: trigger, sample payload, destination schema, and proof plan.
Constraints: Do not build the workflow for me. Find brittle mappings and missing checks.
Output format: three workflow risks, two trace checks, and one simplification.
Verification: Name the execution evidence that proves the workflow ran.
```

</details>

## Build

## Step-by-Step Instructions

### Step 1: Create Notion Database

Do: Set up Notion database to store papers.

Do:
1. Open Notion
2. Create a new database
3. Add required fields

**Database structure:**

| Field Name | Type | Purpose |
|------------|------|---------|
| Title | Title | Paper name (auto-filled) |
| Authors | Text | Author names |
| arXiv URL | URL | Link to paper |
| Category | Select | ML, Physics, CS, etc. |
| Summary | Text | AI-generated summary |
| Date Added | Date | When added |
| Read? | Checkbox | Have you read it? |

**Instructions:**
1. In Notion, create a new page
2. Type `/database` and select "Table - Inline"
3. Rename the database to "Research Papers"
4. Add columns as specified above
5. For "Category", create select options: ML, Physics, CS, Math, Other
6. Copy the database URL (you'll need it later)

---

### Step 2: Create n8n Workflow Structure

Do: Set up basic workflow structure.

Do:
1. Open n8n
2. Create new workflow
3. Add nodes in this order:
   - Webhook (trigger)
   - Set (extract paper ID)
   - HTTP Request (fetch from arXiv)
   - XML (parse XML response)
   - Set (extract fields)
   - OpenAI (summarize)
   - Notion (create page)
   - Respond to Webhook (confirmation)

**Workflow overview:**
<details>
<summary>Show code for this step (code)</summary>

```
Webhook (POST arxiv_url)
  ↓
Set (Extract paper ID)
  ↓
HTTP Request (arXiv API)
  ↓
XML node (Parse XML → JSON)
  ↓
Set (Extract title, authors, abstract, category)
  ↓
OpenAI (Summarize abstract)
  ↓
Notion (Create page)
  ↓
Respond to Webhook (Success message)
```

</details>

---

### Step 3: Configure Webhook Node

Do: Set up webhook to receive arXiv URLs.

**Configuration:**
1. Add **Webhook** node
2. Settings:
   - **HTTP Method:** POST
   - **Path:** `arxiv-summarizer` (or your choice)
   - **Response Mode:** Last Node
3. Copy the webhook URL (you'll need it to test)

**Expected input:**
<details>
<summary>Show code for this step (json)</summary>

```json
{
  "arxiv_url": "https://arxiv.org/abs/2301.12345"
}
```

</details>

**Test the webhook:**

After activating your workflow, n8n will show the live webhook URL in the Webhook node panel (e.g. `https://YOUR-SUBDOMAIN.app.n8n.cloud/webhook/arxiv-summarizer` for n8n Cloud, or `http://localhost:5678/webhook/arxiv-summarizer` for self-hosted). Copy that URL and test it:

<details>
<summary>Show code for this step (bash)</summary>

```bash
curl -X POST <your-webhook-url> \
  -H "Content-Type: application/json" \
  -d '{"arxiv_url": "https://arxiv.org/abs/2301.12345"}'
```

</details>

---

### Step 4: Extract Paper ID

Do: Extract arXiv paper ID from URL.

Do:
1. Add a **Set** node after the Webhook
2. Add an assignment to extract the paper ID:
   - **Name:** `paper_id`
   - **Value:** `{{ $json.body.arxiv_url.split('/').pop() }}`

This splits the URL on `/` and takes the last segment (e.g., `2301.12345`).

**Test:** Paper ID should be extracted (e.g., `2301.12345`)

---

### Step 5: Fetch Paper from arXiv API

Do: Get paper metadata from arXiv API.

Do:
1. Add **HTTP Request** node
2. Configure:
   - **Method:** GET
   - **URL:** `https://arxiv.org/api/query?id_list={{ $json.paper_id }}&start=0&max_results=1`
3. Expand **Options** at the bottom of the node and set:
   - **Response Format:** **Text** (this returns the raw XML string for the next step to parse)

**Test:** You should receive an XML response body with paper information visible in the output panel

---

### Step 6: Parse XML Response

Do: Convert the arXiv XML response into structured JSON fields.

Do:

#### 6a: Add the XML node

1. Add an **XML** node after the HTTP Request node
2. Configure:
   - **Action:** Convert XML to JSON
   - **Property Name:** `data` (this is where the HTTP Request node stores the raw text when Response Format is Text)
3. Run the node: the output will be a nested JSON object mirroring the arXiv XML structure

#### 6b: Extract fields with a Set node

1. Add a **Set** node after the XML node
2. Add assignments to extract the fields you need. The arXiv API wraps results in `feed.entry`, so the paths will look like:

| Field name | Expression |
|------------|------------|
| `title` | `{{ $json.feed.entry.title }}` |
| `abstract` | `{{ $json.feed.entry.summary }}` |
| `published` | `{{ $json.feed.entry.published }}` |
| `arxiv_url` | `{{ $json.feed.entry.id }}` |
| `category` | `{{ $json.feed.entry['arxiv:primary_category']['$'].term }}` |
| `authors` | See note below |

> **Authors:** The `author` field may be a single object or an array, depending on the paper. To safely handle both, use a **Code** node after the XML node with:
> ```javascript
> const entry = $input.first().json.feed.entry;
> const authorField = entry.author;
> const authors = Array.isArray(authorField)
>   ? authorField.map(a => a.name).join(', ')
>   : authorField?.name ?? 'Unknown';
> return [{ json: { ...entry, authors } }];
> ```

> **Note:** Exact JSON paths depend on your n8n version's XML-to-JSON conversion. After running the XML node, inspect the output panel to confirm the actual key names before writing expressions.

**Test:** You should see structured fields (title, abstract, authors, category) in the output panel.

---

### Step 7: Summarize with OpenAI

Do: Create a concise summary of the paper.

Do:
1. Add an **OpenAI** node
2. Configure:
   - **Resource:** **Text**
   - **Operation:** **Generate a Chat Completion**. This operation was called "Message a Model" in older n8n versions; it was renamed starting with n8n 1.117. If your instance still shows "Message a Model," that's the same operation under its old name, not a different one. If you see a separate **Generate a Model Response** option, that's a newer, more powerful operation (uses OpenAI's Responses API, better for tool use and structured JSON): skip it for this lab, since a plain text summary doesn't need it.
   - **Model:** `gpt-4o-mini` (or `gpt-3.5-turbo`)
   - **Messages:** Add two messages:
     1. **Role:** `system` | **Content:** `You are a research assistant. Summarize research papers in 2-3 sentences for non-experts.`
     2. **Role:** `user` | **Content:** `Summarize this research paper abstract: {{ $json.abstract }}`
   - Under **Options** (or additional settings):
     - **Temperature:** `0.7`
     - **Max Tokens:** `150`

**Test:** You should receive a concise summary in the node output

> 💡 **Tip:** n8n renames and reshuffles node operations more often than most tools you'll use this course. When a step here doesn't match your screen, check the [OpenAI node docs](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.openai/) for the current operation names before assuming the lab is wrong.

---

### Step 8: Create Notion Page

Do: Store paper information in Notion database.

#### Step 8a: Set up Notion credentials (one-time)

Before configuring the Notion node, you need an integration token:

1. Go to [https://www.notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Click **+ New integration**, give it a name (e.g., "n8n arXiv bot"), and submit
3. Copy the **Internal Integration Token** (starts with `secret_...`)
4. Back in your Notion workspace, open your "Research Papers" database
5. Click the **...** menu (top right of the page) to **Add connections** to search for and select your integration
6. In n8n, create **Notion** credentials using the integration token

#### Step 8b: Configure the Notion node

1. Add a **Notion** node
2. Configure:
   - **Resource:** **Database Page**
   - **Operation:** **Create**
   - **Database ID / Data Source:** select your "Research Papers" database. Notion's node was overhauled to follow Notion's own API migration: newer versions ask you to pick a **Data Source** instead of pasting a raw Database ID. If you only see a "Data Source" picker, select the one that matches your database's name; you don't need to hunt for an ID.
   - **Title:** `{{ $json.title }}`
   - **Properties:**
     - **Authors:** `{{ $json.authors }}`
     - **arXiv URL:** `{{ $json.arxiv_url }}`
     - **Category:** `{{ $json.category }}` (match your select options)
     - **Summary:** `{{ $json.summary }}` (or `{{ $json.abstract }}` if no AI summary)
     - **Date Added:** `{{ $now }}`
     - **Read?:** false

> 💡 **Tip:** the [n8n Notion node docs](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.notion/) are the fastest way to reconcile "Database ID" vs "Data Source" language if your panel looks different from these instructions.

**Getting Database ID (only if your Notion node asks for a raw Database ID instead of a Data Source):**
1. Open your Notion database
2. Copy the URL
3. Extract the ID (the long string between the last `/` and `?`)
4. Example: `https://www.notion.so/workspace/abc123def456?v=...`
   - Database ID: `abc123def456`

**Property mapping:**
- Map each Notion field to your JSON data
- Use expressions: `{{ $json.field_name }}`
- For select fields, ensure value matches option name

**Test:** Paper should appear in your Notion database

---

### Step 9: Respond with Confirmation

Do: Return success message to webhook caller.

Do:
1. Add **Respond to Webhook** node
2. Configure:
   - **Respond With:** JSON
   - **Response Body:**
     ```json
     {
       "success": true,
       "message": "Paper added successfully",
       "title": "{{ $json.title }}",
       "notion_url": "{{ $json.url }}"
     }
     ```

**Test:** Webhook should return success message

---

### Step 10: Test Complete Workflow

Do: Test the end-to-end solution

**Expected result:**
- Paper metadata fetched from arXiv
- Summary generated (if using AI)
- Page created in Notion
- Success response returned

---

## Submission Guidelines


## Extension Activities (Optional)

1. **Add error handling:** Handle invalid URLs, API errors, etc.
2. **Batch processing:** Accept multiple URLs at once
3. **Auto-categorization:** Use AI to detect paper category
4. **Email notifications:** Send weekly digest of added papers
5. **Notion views:** Create calendar/timeline views in Notion
6. **Add tags:** Automatically tag papers based on content
7. **PDF download:** Download and store PDFs in Notion

---

## Resources

- [arXiv API Documentation](https://arxiv.org/help/api)
- [n8n Notion Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.notion/)
- [n8n Webhook Guide](https://docs.n8n.io/workflows/webhooks/)
- [Notion API Documentation](https://developers.notion.com/)

---

## Troubleshooting

**Issue:** Webhook not receiving data
- **Solution:** Check webhook URL is correct, verify HTTP method is POST, check n8n is accessible

**Issue:** Paper ID extraction fails
- **Solution:** Test URL parsing logic, handle different URL formats, add error handling

**Issue:** arXiv API returns error
- **Solution:** Verify paper ID format, check API rate limits, ensure URL encoding is correct

**Issue:** XML parsing fails
- **Solution:** Check XML structure, confirm the HTTP Request node's Response Format is **Text** and the XML node's Property Name is `data`, then inspect the XML node output before writing Set expressions

**Issue:** Notion page not created or "Could not find database" error
- **Solution:** (1) Confirm you shared the database with your Notion integration (open the database to **...** menu to **Add connections**). (2) Verify you selected the right Data Source or, on node versions that ask for a raw ID, the database ID: it's the 32-character string in the database URL between the last `/` and the `?v=`. (3) Check that property names in the Notion node exactly match your database column names (case-sensitive). (4) Confirm the credential token is the **Internal Integration Token**, not an OAuth token.

**Issue:** Summary is too long/short
- **Solution:** Adjust max_tokens, modify prompt, try different models

## Verify

The reviewer can inspect one run trace and see the observable output in the destination.

## Explain

What is the first failure mode you would monitor if this workflow ran daily?

## Submission Sanity Check

Before you submit:
- Keep only files for this lab.
- Name files clearly.
- Remove secrets, API keys, tokens, and unrelated data.
- Make `lab_proof.md` the entry point for the reviewer.

## Optional Stretch

- Add one operational control: retry handling, error notification, duplicate detection, audit logging, or a second route.
- Create a small UI with vibecoding only if it safely submits or previews the workflow input. Deploy only if no credentials are exposed.

## Progressive tips and templates

Use this section after you try the core path.

### Tip 1: Complete one checkpoint

Finish one task and record its evidence before you start the next task.

### Tip 2: Open only the help for the current task

If the lab contains a collapsed code block, open the block for the current step. The block is a partial template. It is not the complete solution.

### Tip 3: Ask for one missing piece

If you are stuck, state the task, the result you expected, the result you observed, and the smallest check you tried.

## Learning flow and CFU

Use this workflow for the lab.

1. Complete the core path before you start optional work.
2. Work on one step at a time. Use a 20-minute work block.
3. After each block, write one sentence: what changed, what you observed, or what you will check next.
4. If you are stuck for 10 minutes, stop. Record the symptom, two possible causes, and the smallest next check.
5. Use AI for explanation, review, or debugging. Keep the final code, evidence, and decisions in your own files.

### CFU check

Submit `lab_proof.md` with these five items:

- The lab goal and the artifact that you changed.
- One input or run and the evidence that it produced.
- The final output.
- One failure, limitation, or unanswered question.
- One reusable rule for your next lab.

Use short sentences. Name files, commands, inputs, and outputs. This check supports clear technical writing, focused task steps, and structured reflection.
