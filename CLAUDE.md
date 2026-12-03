# CLAUDE.md — Eccles Curriculum Analyzer

Developer context for Claude Code. Read this before writing any code.

---

## What it is

A single-file browser app (`index.html`) for the David Eccles School of Business (University of Utah). It reads course syllabi (PDF, DOCX, XLSX, TXT) via the Anthropic API and extracts structured curriculum data into a filterable database. Output is used for strategic planning, accreditation (AACSB), and AI-integration analysis.

**Owner:** Nate Zwart, Program Director, School of Accounting.

**Who uses it:** Dean's team (Tara Hardison, Allison Boxer, Himanshu Mishra). Non-technical. Zero install steps, no server, no IT involvement.

---

## Hard constraints (do not revisit without asking)

1. **Single HTML file.** All CSS and JS inline. No npm, no build step, no framework.
2. **Direct Anthropic API calls** from the browser (`anthropic-dangerous-direct-browser-access: true`).
3. **Two CDN dependencies only:** mammoth.js (DOCX) and SheetJS (XLSX).
4. **Storage:** auto-save to localStorage; permanent storage is a JSON database file saved/loaded by the user. No cloud sync, no backend.
5. **No new install steps** for the dean's team. If a feature requires a server, it's out of scope.

---

## State object

```js
let S = {
  fields: [...],               // editable extraction fields [{on, name, def}]
  ai_flag_defs: [...],         // AI baseline flag definitions [{on, key, name, def}]
  portrait_defs: [...],        // AI Portrait integration rating definitions [{on, key, name, def}]
  external_partner_def: {...}, // external partner field {on, def}
  engagement_defs: [...],      // engagement activity definitions [{on, key, name, def}]
  engagement_draft: true,      // yellow "Draft" banner shown when true
  skill_targets: {},           // optional per-skill coverage targets {skillName: number}
  rows: [],                    // extracted syllabus rows
  queue: [],                   // upload queue
};
```

### Row schema (current, after all migrations)

```js
{
  id, source, course, dept, level, title, credit_hours,
  section, semester, year, instructor, meeting_pattern, location,
  fields: {},            // {fieldName: value} — custom extraction fields
  skills: [],            // [{skill, intensity, evidence}] — DESB Essential Skills
  nace_skills: [],       // [{skill, intensity, evidence}] — NACE competencies
  blooms: [],            // string[] — Bloom's levels present
  flags: [],             // string[] — AI confidence flags (field names)
  ai_flags: {},          // {key: {value:"Yes|No|not stated", evidence:""}}
  ai_portrait: {},       // {key: {level:"Not present|Low|Medium|High", evidence:"", confidence:"high|medium|low"}}
  external_partners: {}, // {value:"Yes|No|not stated", partner_name:"", evidence:""}
  engagement: {},        // {key: {intensity:"Primary|Secondary|Incidental|Not present", evidence:""}}
  classification: "",    // manually editable classification label
  verified: false,       // human spot-check flag
  extractedAt: "",       // ISO timestamp
}
```

---

## Persistence

**localStorage key:** `"syllabusAnalyzer"` — JSON object:
```js
{version:5, fields, ai_flag_defs, portrait_defs, external_partner_def,
 engagement_defs, engagement_draft, skill_targets, rows}
```

Bump `version` when adding new state keys that need migration. `persist()` / `restore()` handle save and load. `migrateRows()` adds missing fields to old rows so old JSON database files load without errors. Missing fields show as "Not analyzed" in the UI, not "No."

**Migration functions** (each adds defaults for a new config section):
- `migrateFields(fields)` — rebuilds in DEFAULT_FIELDS order, preserves custom fields
- `migrateAIFlagDefs(defs)` — merges saved with defaults by key
- `migratePortraitDefs(defs)` — merges saved with defaults by key
- `migrateExternalPartnerDef(def)` — merges with DEFAULT_EXTERNAL_PARTNER_DEF
- `migrateEngagementDefs(defs)` — merges saved with defaults by key

---

## Extraction fields (editable in Fields tab)

### Standard (always extracted, not in Fields tab)
Course number, department, level, title, credit hours, section, semester, year, instructor, meeting pattern, location, Essential Skills (11), NACE competencies (8), Bloom's levels, AI confidence flags.

### Custom extraction fields (`S.fields`)
Defined in `DEFAULT_FIELDS`. Each has `{on, name, def}`. The `def` is the plain-language instruction the AI follows. Active when `on: true`. Users can add/remove/redefine in the Fields tab.

Default fields: Learning Outcomes, Topics Covered, Assessment Methods, Engagement Activities, Reading Materials, Additional Required Materials, Attendance Policy.

### AI Baseline Flags (`S.ai_flag_defs`)
Six Yes/No flags per course. Defined in `DEFAULT_AI_FLAG_DEFS`. Each has `{on, key, name, def}`.

| Key | Meaning |
|---|---|
| `ai_policy_stated` | Syllabus has any explicit AI policy statement |
| `ai_in_learning_outcomes` | AI appears in the formal learning outcomes list |
| `ai_tools_required` | At least one assignment requires AI tools |
| `ai_prohibition_primary` | Ban/restriction is the dominant or only AI content |
| `ai_covered_as_topic` | AI is taught as course content (not just policy) |
| `ai_permitted_not_required` | AI is allowed but not required |

**Derived flag `ai_behind`** — computed by `isAIBehind(r)`, not extracted:
```js
function isAIBehind(r){
  const f = r.ai_flags||{};
  const v = k => ((f[k]||{}).value||"").toLowerCase();
  if(v("ai_prohibition_primary")==="yes") return true;
  return v("ai_policy_stated")==="no" && v("ai_in_learning_outcomes")==="no" && v("ai_tools_required")==="no";
}
```
Change this one function to change the "behind" logic.

### AI Portrait Integration Ratings (`S.portrait_defs`)
Four ratings per course. Scale: Not present / Low / Medium / High. Defined in `DEFAULT_PORTRAIT_DEFS`. Each has `{on, key, name, def}`.

| Key | Competency |
|---|---|
| `ai_knowledge` | AI Knowledge and Understanding |
| `ai_human_collaboration` | Human-AI Collaboration |
| `ai_ethics_responsible` | Ethical and Responsible AI Use |
| `ai_adaptability` | Adaptability and Continuous Learning |

Each rating stored as `{level, evidence, confidence}`. Boilerplate AI policy alone can never score above Low (enforced in the prompt).

### External Partners (`S.external_partner_def`)
Single Yes/No flag `external_partners`. Stored as `{value, partner_name, evidence}`. Guest speakers default to No but are captured in evidence.

### Engagement Activities (`S.engagement_defs`)
Eight activity types. Same intensity scale as skills: Primary / Secondary / Incidental / Not present. Stored as `{intensity, evidence}` per activity per row. Defined in `DEFAULT_ENGAGEMENT_DEFS`. Each has `{on, key, name, def}`.

| Key | Activity |
|---|---|
| `case_discussion` | Case-Based Discussion |
| `simulation_game` | Simulations or Games |
| `peer_review` | Peer Review / Feedback |
| `group_project` | Group Projects / Team Learning |
| `experiential_fieldwork` | Experiential Field Work |
| `presentation` | Presentation-Based Assignments |
| `debate` | Debate |
| `case_competition` | Case Competition |

**Draft mode:** `S.engagement_draft = true` shows a yellow banner on the Engagement tab and a "Draft" badge in the Fields tab. Dismissed via "Mark as Confirmed" button, which sets `engagement_draft = false` and persists.

### Per-Skill Coverage Targets (`S.skill_targets`)
Optional object `{skillName: number}`. Leave a skill out (or blank) to use the global gap threshold. Edited inline in the Coverage Analysis tab's target row. Affects gap coloring in the coverage table, skills matrix grand totals, and printed report.

---

## buildSystemPrompt()

Dynamically constructs the AI prompt from all active field definitions. Order: custom fields → AI flags (if any on) → portrait ratings (if any on) → external partner (if on) → engagement activities (if any on) → standard items.

The JSON output shape at the end of the prompt mirrors the same structure. Add a new block by:
1. Building a `xxxBlock` string from active defs
2. Building a `xxxShape` string with the JSON schema
3. Appending `${xxxBlock}` to the prompt body and `${xxxShape}` to the JSON shape

---

## Row-push locations (keep in sync)

There are three places that build a row object and push to `S.rows`:
1. **runBtn** handler (~line 644) — initial extraction
2. **reextractFileInput** handler (~line 854) — bulk re-extract
3. **detailReextractInput** handler (~line 1066) — single-row re-extract from detail editor

Whenever a new row field is added, update all three. Each has slightly different indentation.

---

## Tabs and render functions

| Tab (`data-tab`) | Render function(s) |
|---|---|
| `upload` | `renderQueue()` |
| `results` | `renderResults()` |
| `skills` | `renderSkills()` |
| `dashboard` | `renderDashboard()` |
| `coverage` | `renderCoverage()` |
| `aimatrix` | `renderAIMatrix()` |
| `engagement` | `renderEngagement()` |
| `fields` | `renderFields()`, `renderAIFlagDefs()`, `renderPortraitDefs()`, `renderExternalPartnerDef()`, `renderEngagementDefs()` |
| `settings` | (static) |
| `help` | (static) |

Tab switches trigger the relevant render function via the `nav button` click handler. `renderCoverage()` and `renderSkills()` are also called on initial load and after database load.

---

## AI Matrix tab

Two sections rendered by `renderAIMatrix()`:

**Part A — Baseline table:** one row per unique course, columns = six AI flags + ai_behind. Multi-section courses aggregate with "Yes wins." Filtered by semester, dept, classification, and "Behind Only" toggle. `_aiCourseMap` (module-level Map) is the cache used by CSV export handlers.

**Part B — Portrait heatmap:** one row per unique course, columns = four portrait categories. Cells shaded by level (CSS classes `portrait-high/medium/low/np/na`). Click → evidence/confidence popover via `showPopover()`. Summary row at bottom shows count at each level per category. Same filters as Part A.

---

## Engagement tab

Rendered by `renderEngagement()`. Groups courses by department (same pattern as skills matrix). Two view modes:
- **Presence** (default): green "Yes" chip or "—" per activity. Present = intensity is not "Not present."
- **Intensity**: colored dots matching skills matrix (●P ●S ○I).

`_engCourseMap` (module-level Map) is the cache used by CSV export. Clicking any cell shows evidence popover. Filters: semester, dept, level.

---

## Coverage Analysis tab

Rendered by `renderCoverage()`. Gap cells compare each skill's coverage against `effectiveTarget(skill)`:
- Custom target if `S.skill_targets[skill]` is set
- Global gap threshold otherwise

Bottom row of the table: "Per-skill target (%)" with editable number inputs. Blank = use global. Change event saves to `S.skill_targets` and re-renders. Source label ("custom"/"global") shown below each input.

---

## Skills Matrix tab

Rendered by `renderSkills()`. Grand totals row shows coverage percentage with red/green indicator against per-skill target. Read-only "Target" row below shows effective threshold + source ("custom"/"global") per skill. Edit targets in Coverage Analysis.

---

## Utilities

- `showPopover(anchor, html)` — fixed-position click popover with auto-dismiss
- `esc(s)` — HTML-escape
- `uid()` — random ID
- `download(name, content, type)` — file download helper
- `parseCourse(course)` — extracts dept and level from course number string
- `isAIBehind(r)` — computes the derived AI Behind flag

---

## CSS conventions

- Utah crimson accent: `#BE0000`
- Gap cells: `class="gap-cell"` (orange outline, defined in `<style>`)
- Portrait level classes: `portrait-high`, `portrait-medium`, `portrait-low`, `portrait-np`, `portrait-na`
- Skill intensity classes: `intensity-P` (red), `intensity-S` (blue), `intensity-I` (gray)
- Active nav button: `class="btn-active"`

---

## AI rules

- "not stated" = genuinely absent from the document. Never guessed.
- `confidence_flags` = fields where the AI was uncertain about a value it did provide (not just absent fields).
- Flagged cells and "not stated" cells render yellow in Results.
- Boilerplate university policy (ADA, Title IX) is ignored unless a field definition asks for it.

---

## Open questions (from AI_AND_ENGAGEMENT_FEATURES.md)

1. Does the `ai_behind` logic match what Allison means by "truly behind"?
2. Keep all six baseline flags, or only Allison's four?
3. What does "% integrated" mean for Portrait ratings — sessions, graded points, or outcomes?
4. Should AI portrait scale (Low/Medium/High) match skills scale (Primary/Secondary/Incidental)?
5. Do guest speakers count as external partners?
6. Dean's team to review and confirm engagement activity definitions (currently draft).
7. Is the presence/intensity toggle an acceptable compromise for engagement?
8. Who sets per-skill coverage targets, and are there any initial values?
