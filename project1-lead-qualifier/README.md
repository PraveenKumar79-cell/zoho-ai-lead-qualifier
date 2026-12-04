# Project 1 — AI Lead Qualifier (Zoho CRM + Claude)

> **Portfolio one-liner:** Every new lead in Zoho CRM is automatically scored
> (0–100, Hot/Warm/Cold), summarised for the sales rep, given a next action and a
> personalised first email — and Hot/Warm leads get a follow-up task. Zero manual
> triage.

**Demo video (2 min):** https://www.loom.com/share/cb8bb25844e44b32ab26ebbe0b41e012

## The problem
Sales teams receive leads from web forms, chat, trade shows and referrals.
Someone has to read each one, decide if it's worth chasing, and write a first
email. That's slow (leads go cold) and inconsistent (depends on who reads it).

## The solution

```
New lead created in Zoho CRM
        │  (Workflow rule: On Create)
        ▼
Deluge custom function  ai_lead_qualifier
        │  builds prompt: ICP + scoring rubric + lead data
        ▼
Claude API (claude-haiku-5-5, structured JSON output)
        │  returns score, rating, summary, next action, email draft
        ▼
Zoho CRM: lead fields updated  ──►  Task created for owner (Hot = today, Warm = +2 days)
```

**Tools used:** Zoho CRM, Deluge, Claude API (Messages API, structured outputs),
CRM org variables, workflow rules.

## Results so far

| Check | Status |
|---|---|
| 6 AI fields and 5 test leads created in Zoho CRM | ✅ Done |
| Function run by hand on a test lead (Priya Nair) | ✅ Done: score 10, rating Cold, summary, next action and email draft written back, AI Processed = true, no task created (correct for a Cold lead) |
| Prompt fix: no invented earlier contact, line-break fix in subject | ✅ Written, ⏳ not yet re-tested in Zoho |
| Re-test on a Hot lead (Ananya Rao, expected Hot with a follow-up task) | ⏳ Pending |
| Workflow rule triggers the function automatically | ✅ Done: runs when Lead Status is edited (tested). Create trigger still to add |
| Time saved per lead | ⏳ Not measured yet |

**Example output (Priya Nair, a lead with almost no data):**
- **Score:** 10, **Rating:** Cold
- **Summary:** notes the missing role, company, industry, size and description
- **Next action:** send a short discovery email before spending call time
- **Email draft:** a short first-touch email, which still needs the fix described above

## Screenshots

**1. The Deluge function in Zoho** ([docs/delugecode.png](docs/delugecode.png))
The function reads the lead, calls the Claude API and writes the results back.

**2. AI fields on Ananya Rao's lead** ([docs/filled%20ai%20fields.png](docs/filled%20ai%20fields.png))
AI Score 92, AI Rating Hot, the next action and the email draft.

**3. Follow-up task created automatically** ([docs/task%20created.png](docs/task%20created.png))
"[Hot lead] Call within 24h…", High priority, due the same day.

**4. Execution log** ([docs/responselog.png](docs/responselog.png))
A successful run on Sara Thomas (score 8, Cold). It shows the Zoho read, the Claude call (about 1.1K input and 0.3K output tokens) and the write-back.

## Files
| File | What it is |
|---|---|
| [ai_lead_qualifier.dg](ai_lead_qualifier.dg) | The Deluge function — paste into Zoho |
| [prompt.md](prompt.md) | Prompt design, rubric and reasoning behind it |
| [sample-leads.csv](sample-leads.csv) | 5 test leads (Hot, Warm, Cold, incomplete) to import |

---

## Setup (about 30 minutes)

### 1. Get a Claude API key
1. Go to **console.anthropic.com** → sign up → **Billing** → add a small credit ($5 is plenty).
2. **API Keys → Create Key**. Copy it (starts with `sk-ant-`). Never paste it into code or GitHub.

### 2. Store the key safely in Zoho
Zoho CRM → **Setup → Developer Hub → Variables → Create Variable**
- Name / API name: `anthropic_api_key`
- Type: Single Line, Value: your key

### 3. Create the custom Lead fields ✅ (done via the Zoho connector on 2026-12-03)
The fields below already exist. Fields created through the API may not show on the
page yet: open **Setup → Customization → Modules and Fields → Leads → Standard layout**,
add a section **"AI Insights"**, and drag the 6 fields from *Unused Fields* into it.

Test leads already created (use any id when you click **Run** on the function):
Ananya Rao `184726000001186001` · Rahul Mehta `184726000001186002` ·
Sara Thomas `184726000001186003` · David Lee `184726000001186004` ·
Priya Nair `184726000001186005`

Field reference:

| Field label | Type | API name (auto) |
|---|---|---|
| AI Score | Number | `AI_Score` |
| AI Rating | Pick List: Hot, Warm, Cold | `AI_Rating` |
| AI Summary | Multi Line (Large) | `AI_Summary` |
| AI Next Action | Single Line | `AI_Next_Action` |
| AI Email Subject | Single Line | `AI_Email_Subject` |
| AI Email Draft | Multi Line (Large) | `AI_Email_Draft` (body only) |
| AI Processed | Checkbox | `AI_Processed` |

Put them in a new section called **"AI Insights"** — it looks great in demos.

### 4. Create the function
**Setup → Developer Hub → Functions → + New Function**
- Name: `ai_lead_qualifier`, Category: **Automation**
- **Edit Arguments**: add `leadId` (type: Int), map it to *Leads → Lead Id*
- Paste [ai_lead_qualifier.dg](ai_lead_qualifier.dg) → **Save**
- **Run** it once with an existing lead id to test; read the `info` lines in the log.

### 5. Trigger it automatically
**Setup → Automation → Workflow Rules → Create Rule**
- Module: Leads, When: **On a record action → Edit**, with the field **Lead Status** selected
- Instant action: **Function → ai_lead_qualifier**

The function skips leads already marked AI Processed, so each lead is scored once.
Tested: changing a lead's status runs the function automatically.

*Note:* the rule runs when Lead Status is edited, not when a lead is created. To score
every new lead on creation, create a second rule with **On a record action → Create**
and the same action. The AI Processed check prevents duplicate scoring.

### 6. Test with sample data
**Leads → Import** → [sample-leads.csv](sample-leads.csv) (note: imports may not fire
workflows — tick "trigger workflow" if shown, or create 2–3 leads by hand).
Expected: Ananya ≈ Hot, Rahul/David ≈ Warm–Hot, Sara ≈ Cold, Priya ≈ Cold with "missing data".

---

## Cost & tuning
- The function uses **claude-haiku-5-5** for lower cost during testing. One lead is about 1–2K tokens, so the cost is well under a cent per lead on Haiku.
- For best quality, change `modelId` to `claude-opus-5-5` (about 40× the cost) and compare the results on your sample leads.
- Edit the `ICP` text at the top of the function to fit any business.

## Ideas to extend (shows initiative in interviews)
1. **Send the email** automatically for Hot leads with `sendmail` (or keep human review — explain the trade-off).
2. **Notify on Zoho Cliq / Slack** when a Hot lead arrives.
3. **Accuracy check**: score 30 old leads with known outcomes; report agreement %.
4. **Same flow in n8n**: Zoho trigger → Anthropic node → Zoho update (proves tool flexibility).
5. **Claude connector demo**: ask Claude (with the Zoho CRM connector) "show me today's Hot leads and draft call notes".

## Portfolio checklist
- [x] Code, prompt notes and setup guide on GitHub (no API key in the repo)
- [x] Zoho fields, test leads and a successful manual run
- [ ] Re-test on Ananya Rao and confirm the Hot follow-up task appears
- [x] Workflow rule runs the function automatically (Lead Status edit, tested)
- [ ] Add a Create trigger so new leads are scored on creation
- [x] 2-min Loom: create a lead → refresh → AI fields + task appear (linked at the top)
- [ ] Screenshot of the "AI Insights" section
- [ ] Measure triage time before and after, then replace the estimate with the real figure
