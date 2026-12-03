# Eccles-Curriculum-Analyzer: AI Integration + Engagement Features

**For Claude Code:** Read this whole file first. Before writing any code, look at the existing codebase and CLAUDE.md, then give me a plan that covers:
- the current JSON output schema
- how editable extraction fields and their definitions work today
- how the dashboard matrices are built

Then propose exactly where each feature below plugs in. Build in the order listed in "Build order" at the bottom.

**Reference doc:** `docs/Portrait_AI_Ready_Graduate_08-2026.pdf` (Eccles "Portrait of an AI-Ready Business Graduate"). The appendix on pages 2-3 has the detailed competency bullets used for the AI definitions below.

**Who's asking:**
- Tara Hardison (Assistant Dean, Undergraduate Programs), working with Jen and Jess
- Allison Boxer and Himanshu Mishra (AI strategy side)

The two groups want slightly different things in a couple of places. Where that happens, the spec below supports both and lets the user switch views. Don't force a single answer.

---

## Ground rules for all new fields

1. **Every new field is an editable extraction field.** Use the same pattern the app already uses: a name, an output type, and a plain-language definition the AI reads when tagging. The dean's team has to be able to tweak definitions without touching code.
2. **Every answer includes evidence.** Store a short quote or paraphrase from the syllabus plus where it was found (section name or page). This supports the human spot-check step. If there's no evidence, the answer is "No" or "Not present," not a guess.
3. **Backward compatible.** Existing saved JSON without these fields must still load. Missing fields show as "Not analyzed," not "No."
4. **Keep it handoff friendly.** No new install steps or accounts for the dean's team. Follow whatever architecture CLAUDE.md describes.
5. **Update CLAUDE.md** when done so the new fields, definitions, and dashboard views are documented.

---

## Feature 1: AI Baseline Flags (Yes/No)

**Goal:** Quickly flag syllabi that are "truly behind" on AI.

**Requested by:** Allison (Nov 12 email). Tara's earlier list added two more items. Build all six; it's cheap and the team can hide any they don't want.

| Field key | Question | Source |
|---|---|---|
| `ai_policy_stated` | Does the syllabus state an AI policy (any stance: prohibited, limited, permitted, required)? | Allison |
| `ai_in_learning_outcomes` | Is AI literacy, or any AI skill, mentioned in a stated learning outcome? | Allison + Tara |
| `ai_tools_required` | Are AI tools required for any classroom activity or assignment? | Allison + Tara |
| `ai_prohibition_primary` | Is prohibiting or restricting AI use the main way the syllabus talks about AI? | Allison |
| `ai_covered_as_topic` | Is AI covered as a course topic (a class session, module, or reading about AI)? | Tara |
| `ai_permitted_not_required` | Are AI tools allowed but not required? | Tara |

**Draft definitions to seed the fields with:**
- **AI policy stated:** Yes if the syllabus has any explicit statement about student use of generative AI tools (ChatGPT, Claude, Copilot, etc.), even one sentence. A generic academic integrity statement that never mentions AI is No.
- **AI in learning outcomes:** Yes only if AI appears in the formal learning outcomes or objectives list. AI mentioned elsewhere does not count here.
- **AI tools required:** Yes if at least one activity or graded assignment requires students to use an AI tool.
- **AI prohibition is primary:** Yes if the only or dominant AI content is a ban or restriction on use, with no AI-related activities, topics, or outcomes. No if the syllabus has no AI mention at all.
- **AI covered as topic:** Yes if course content teaches about AI (how it works, its business uses, its risks), not just whether students may use it.
- **AI permitted not required:** Yes if students may use AI on some or all work but no assignment requires it.

**Derived field:** `ai_behind` (Yes/No). Working rule, to be confirmed with Allison (see Open Questions):
`ai_behind = true` if (no policy AND no AI in outcomes AND no AI tools required) OR `ai_prohibition_primary` is true.
Make this rule easy to change in one place.

---

## Feature 2: AI Portrait Integration Ratings

**Goal:** Measure how deeply each course builds the AI competencies in the Portrait of an AI-Ready Graduate.

**Requested by:** Allison.

**Scale** (Allison referenced the low/medium/high idea and ~20/40/60% integration):

| Level | Rough meaning | Working rubric |
|---|---|---|
| Not present | 0% | No evidence in the syllabus. |
| Low | ~20% | Brief mention: one class session, one small assignment, or policy language that touches the competency. |
| Medium | ~40% | Shows up in several sessions or assignments, OR is part of a stated learning outcome. |
| High | ~60%+ | A recurring thread through the course: multiple graded assignments, explicitly assessed, and usually in the learning outcomes. |

**Rule:** Boilerplate AI policy text alone can never score above Low in any category.

**The four categories** (Allison's names; each one maps to parts of the Portrait):

### `ai_knowledge` (AI Knowledge and Understanding)
Understanding AI capabilities, limitations, and applications in business.
*Look for:* how AI models are trained, why they produce confidently wrong output, automation vs. augmentation vs. agency, AI-specific data risks (training bias, hallucination), AI governance and compliance in business.
*Portrait sections:* AI and Digital Systems; Data and Decision-Making.

### `ai_human_collaboration` (Human-AI Collaboration)
Using AI effectively to enhance analysis, creativity, communication, and decision-making.
*Look for:* assignments where students prompt, evaluate, and iterate on AI output; fact-checking or stress-testing AI work; choosing tools for a task; redesigning workflows with AI; human-in-the-loop checkpoints; AI as a brainstorming or analysis partner; AI-integrated portfolio projects.
*Portrait sections:* Human-AI Collaboration; Critical Thinking and Judgment; Communication; Problem Solving.

### `ai_ethics_responsible` (Ethical and Responsible AI Use)
Understanding bias, privacy, transparency, and accountability.
*Look for:* disclosure of AI use, bias in AI output, privacy and data stewardship, accountability for AI-assisted decisions, when NOT to use AI, keeping humans in the loop for consequential decisions.
*Portrait sections:* Ethical and Responsible; Human-Centered; parts of Data and Decision-Making.

### `ai_adaptability` (Adaptability and Continuous Learning)
Developing the ability to learn and evaluate emerging AI tools and capabilities.
*Look for:* exploring or comparing multiple AI tools, reflecting on AI mistakes, evaluating new tools, staying current with AI developments, entrepreneurial use of AI.
*Portrait sections:* Curious and Adaptable; Entrepreneurial and Growth-Oriented.

Each rating stores: `level`, `evidence` (quote/paraphrase + location), and `confidence` (high/medium/low) so reviewers know which ones to spot-check first.

---

## Feature 3: External Partners Flag (Yes/No)

**Requested by:** Tara (Nov 13).

**Field key:** `external_partners`

**Draft definition:** Yes if students directly engage with an organization or community group outside the university as part of the course. Examples: site visits, community-based projects, client or consulting projects for a real organization, projects judged or sponsored by a company. Store the partner name if the syllabus gives one.

Guest speakers are an open question (see below). Default them to **No** until the team decides, but capture them in the evidence so we can flip the rule later without re-running everything.

---

## Feature 4: Dashboard AI Matrix

**Goal:** One view that shows AI integration across all courses at a glance.

**Part A: AI Baseline table**
- Rows = courses. Columns = the six Yes/No flags plus `ai_behind`.
- Check / X icons, with "Not analyzed" shown as a dash.
- Summary bar on top, for example: "14 of 52 syllabi have no AI policy" and "9 flagged as behind."
- Sort and filter by `ai_behind`.

**Part B: Portrait Integration heatmap**
- Rows = courses. Columns = the four AI categories.
- Cells shaded by level (Not present / Low / Medium / High) with the level text in the cell too. Don't rely on color alone.
- Summary row at the bottom: the share of courses at each level, per category.
- Clicking a cell shows the evidence and confidence.

**Both parts:**
- Use the same filters the dashboard already has (department, term, etc.).
- CSV export, matching how other matrices export.
- Match the look of the existing skills matrix.

---

## Feature 5: Engagement Activities Matrix

**Requested by:** Tara (list provided; definitions still needed from the dean's team).

**Activity buckets with DRAFT definitions.** These are placeholders so the build isn't blocked. Mark them in the UI as "Draft: pending dean's team review" until Nate removes the label.

| Key | Activity | Draft definition |
|---|---|---|
| `case_discussion` | Case-based discussion | Class discussion built around analyzing a business case (written case or real company scenario). |
| `simulation_game` | Simulations or games | Students make decisions in a simulated environment or structured game (business sims, market sims, role-play games). |
| `peer_review` | Peer review or feedback exercises | Students evaluate and give structured feedback on classmates' work. |
| `group_project` | Group projects or team-based learning | Graded work completed in teams, or a team-based learning structure. |
| `experiential_fieldwork` | Experiential field work | Learning outside the classroom: site visits, company tours, observations, field research. |
| `presentation` | Presentation-based assignments | Graded oral presentations, individual or team (pitches, poster sessions, final presentations). |
| `debate` | Debate | Structured argument where students or teams defend assigned positions. |
| `case_competition` | Case competition | Teams solve a case and present to judges in an internal or external competition. Different from in-class case discussion. |

**Data model (supports both stakeholder groups):**
- Tara's group wants **presence** (Yes/No). Allison and Himanshu likely want **intensity**.
- Store intensity using the same scale skills already use (Primary / Secondary / Incidental / Not present) plus evidence.
- Derive presence from it: anything other than Not present = Yes.
- Dashboard gets a toggle: **Presence view** (default) and **Intensity view**.

Note: `experiential_fieldwork` overlaps with the `external_partners` flag. Keep both; they answer different questions.

---

## Feature 6: Per-Skill Coverage Targets

**Requested by:** Allison and Himanshu want targets; Tara's group is fine with the global gap threshold.

**Build it so both work:**
- Keep the current global gap threshold as the default.
- Add an optional target per skill in settings, for example "Written Communication: 70%." Leave it blank to use the global number.
- The skills matrix shows each skill's target and flags skills below target.
- Display the source of each threshold, for example "70% (custom)" vs "50% (global)".

---

## Open Questions (Nate to confirm with Tara / Allison)

1. **"Behind" rule:** Does the `ai_behind` logic in Feature 1 match what Allison means by "truly behind"?
2. **Final flag list:** Keep all six baseline flags, or only Allison's four?
3. **What "% integrated" means:** Share of class sessions? Graded points? Learning outcomes? The rubric in Feature 2 is a working guess.
4. **Scale naming:** AI uses Low/Medium/High; skills use Primary/Secondary/Incidental. OK to have two scales, or should they match?
5. **Guest speakers:** Do they count as external partners?
6. **Engagement definitions:** Dean's team to review and replace the draft definitions in Feature 5.
7. **Engagement data model:** Is the presence/intensity toggle an acceptable compromise?
8. **Skill targets:** Who sets the per-skill numbers, and are there any yet?

---

## Build order

1. Review the codebase and write the plan (no code yet).
2. Feature 1: AI baseline flags + evidence + `ai_behind`.
3. Feature 2: Portrait integration ratings.
4. Feature 3: External partners flag.
5. Feature 4: Dashboard AI matrix.
6. Feature 5: Engagement activities (draft definitions, presence/intensity toggle).
7. Feature 6: Per-skill targets.
8. Test against the sample syllabi (include at least one with no AI mention, one AI-prohibited, and one with AI assignments). Then update CLAUDE.md.

After each feature, stop and summarize what changed so Nate can test before moving on.
