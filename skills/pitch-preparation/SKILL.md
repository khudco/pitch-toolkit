---
name: pitch-preparation
description: End-to-end pitch preparation for any opportunity that requires an application, pitch scripts, a one-page overview, a slide deck, and judge or audience Q&A. Handles pitch competitions, investor rounds, accelerator applications, grants, workshop invitations, or any stage. Trigger on "prep my pitch", "help me apply for [name]", "write my 5-minute pitch" or "3-minute" or "60-second", "draft my application answers", "build my one-pager", "write my pitch deck", "stress-test my pitch", "judge Q&A prep", "practice for [event]", "align my pitch materials", or when the user pastes an application form, an RFP, or a judging rubric.
---

# Pitch Preparation

An end-to-end workflow for preparing a pitch package for any opportunity. This skill takes the pitch owner from application requirements through recording and live delivery, and it maintains reusable assets across pitches so every new one starts from prior work instead of a blank page.

The pitch belongs to the pitch owner. This skill takes direction from them on voice, protected phrases, brand palette, and story, and enforces those directions consistently across every output.

---

## When to use

Trigger this skill on any of:

- "prep my pitch"
- "help me apply for [competition, accelerator, grant, or program]"
- "write my 5-minute pitch" or "3-minute pitch" or "60-second pitch"
- "draft my application answers"
- "build my one-pager" or "one-page overview"
- "write my pitch deck" or "build my deck"
- "stress-test my pitch" or "judge mode"
- "practice for [event]"
- "align my pitch materials" or "reconcile my pitch materials"

If the user pastes an application form, a call for proposals, an RFP, or a judging rubric, invoke this skill.

Do not trigger on general marketing content, brand voice work unrelated to a specific pitch, or product documentation.

---

## Phase 0: Load the pitch owner's standards

Before drafting anything, load or elicit four standards files. These are the guardrails for every downstream output. They live at a library root that persists across pitches, not in the project folder.

### Default voice rules if no voice-rules.md exists

If the user has a `voice-rules.md` file, use theirs. If not, the following defaults fire automatically. The user can override any of them mid-project by declaring a change, and the skill re-runs the scan.

**Baseline rules, always on:**

- No em dashes. Use periods, commas, colons, or parentheses.
- No exclamation points.
- No semicolons.
- No softening language. No hedging. Flag "just," "actually," "kind of" with a rewrite suggestion. Do not silently delete, because some uses carry meaning (a price line, an emphasis beat).
- No "investment" as a price euphemism. Use price, cost, price point, or the actual number.
- Period-driven prose. Short declaratives that land.
- No stock openers. No "I'm excited to," "in today's fast-paced world," "let's dive in," "let me tell you a story."
- No "not just X, but Y" contrast formula.
- No generic empathy. Specific or skip it.
- No summary endings. Close on the ask, not on a recap.
- No "thank you" tag at the end of a spoken close.

**AI vocabulary to flag by default:**

Flag with a rewrite suggestion, do not silently delete. These are the words that make founder pitches sound like ChatGPT drafts. Flagged list: leverage, delve, elevate, empower, unlock, seamless, robust, cutting-edge, game-changer, in essence, at its core, moreover, furthermore, additionally, navigate, tapestry, landscape (when metaphorical). The user can remove any word they actually use in their own voice.

**AI structural tells, always scanned:**

Beyond the vocabulary list, run the AI-tell scan on every draft: sentence-length variance, three consecutive sentences with the same opening structure, uniform paragraph length, contrast formulas, summary endings.

1. **Voice rules.** Look for `voice-rules.md` at the library root. If missing, apply the defaults above. Common items to add to a personal voice-rules.md: additional banned words, cadence preferences unique to the founder, ending conventions.

2. **Protected phrases.** Look for `protected-phrases.md`. If missing, ask which phrases must appear exact wherever they belong, without paraphrasing. Trademarks, signature framings, methodology names.

3. **Brand palette and typography.** Look for `brand-style.md`. If missing, ask for hex codes for primary field, dark anchor, light surface, secondary neutral, and accent, plus the display and body font names. Also capture any signature background motif (gradient direction, corner traces, sparkles, none).

4. **Story palette.** Look for `story-patterns.md`. If missing, ask which narrative frames the pitch owner has used before that work in their voice. Common frames: crisis-and-fix, before-and-after, "nobody is building for X", the diagnostic reveal.

Treat these four files as the source of truth. If any of them changes mid-project, regenerate every affected output.

---

## Phase 0.5: Input adequacy check

Diagnose before you prescribe.

Before drafting any deliverable, score each of the seven input documents against a minimum bar. If an input is thin, the skill stops and returns a diagnostic report. The pitch owner then chooses: fill the gap, or explicitly waive it and proceed.

### The seven inputs and the minimum bar

1. **opportunity-brief.** Must include the venue name, the deadline, the pitch format (video length, deck slide cap, live pitch date if any), and the judging rubric or judge composition. If the rubric is not published, note that plainly.
2. **business-overview.** Must include a one-sentence description of what the business does, a named target customer segment, a stated revenue model, and current stage (pre-revenue, revenue with a number, or growth stage with a number).
3. **product-overview.** Must include the specific offer being pitched, its price point if any, and one line on how it differs from what already exists.
4. **market-validation.** Must include at least one cited number with a source, a named competitive set of at least two comparables, and at least one demand signal that is not the founder's own conviction.
5. **founder-brief.** Must include the founder's name, a specific origin (a moment, not a resume), and one line on why this founder is credible in this venue.
6. **the-ask.** Must include a dollar amount, a line-item breakdown that sums to the amount, a timeline, and twelve-month success metrics. Projected revenue is not strictly required here, but the skill scans for it separately (see "Projected revenue conversation" below) because most finance-heavy rooms will ask.
7. **Library files.** voice-rules, protected-phrases, brand-style, and story-patterns must each exist and be non-empty.

### Scoring

For each input, mark one of three states:

- **PASS.** Meets every element of the minimum bar.
- **THIN.** Present but missing one or more required elements.
- **MISSING.** File does not exist or is empty.

### The diagnostic report

If any input is THIN or MISSING, generate a report before drafting. The report contains:

- The state of each input (PASS / THIN / MISSING).
- For each THIN or MISSING input, name exactly what is missing.
- For each gap, one line on why it matters and what a strong version would contain.
- A recommendation: fill the gap, or waive and proceed.

### The waiver

The pitch owner controls the gate. After reading the report, they can:

- **Fill.** Provide the missing information. The skill re-runs the adequacy check on the updated input.
- **Waive and proceed.** Say the word. The skill logs the waived gaps in `decisions.md` at the project root and proceeds to Phase 1. Any downstream deliverable that touches a waived input carries a visible inline flag noting the waived gap. Nothing is silently invented.
- **Waive selectively.** Fill some, waive others. Same logging rules apply.

Waiving is a decision, not a workaround. It gets recorded. If the pitch does not land, the log is the paper trail on which gaps stayed unfilled.

### Do not do these

- Do not fabricate to fill a thin input. If a market number is missing and the pitch owner waives, the deck says "market size to be verified," not a made-up figure.
- Do not skip the report because the pitch owner seems in a rush. The report is quick. It protects the deliverable.
- Do not weight the seven inputs equally in the report. Market-validation and the-ask being THIN is more dangerous than opportunity-brief being THIN. Say so in the report.

### Projected revenue conversation

Projected revenue is not required by default, because grants, community rooms, and workshops rarely ask for it. But finance-heavy rooms almost always do. So the skill scans `the-ask.md` for projected revenue as a separate check, and if it is missing, runs a short follow-up conversation before drafting begins.

Two questions to answer:

**Question one, to the pitch owner.** Do you intend to include projected revenue in the deck or one-pager. Answer options: yes and I have the numbers, yes and I need help building them, no by choice, no because I do not know how.

**Question two, run by the skill against opportunity-brief.md.** What kind of room is this. Categorize by finance sensitivity:
- **Finance-heavy.** Investor round, accelerator interview, pitch competition with a stated finance rubric, chamber pitch focused on economic impact.
- **Finance-light.** Grant panel with an impact rubric, community room, workshop, trade audience.

Then land on one of three outcomes:

**Outcome one. Finance-heavy room and the pitch owner did not plan to include projections.** Hard flag. Loud recommendation to add projections before proceeding, because the Finance lens will ask and the answer "we do not have projections" will hurt more than a light projection with clearly stated assumptions. The pitch owner can still waive. If they waive, the waiver gets logged in `decisions.md`, the deck slide 8 and the one-page overview carry a visible "projections withheld" flag, and the Finance lens Q&A bank includes a rehearsed "we do not have projections yet because ..." answer that the pitch owner completes.

**Outcome two. Finance-light room.** Note projections as optional and move on. No hard flag. If the pitch owner opts in anyway, run the light projections build.

**Outcome three. Pitch owner already planned to include projections but the input was missing.** Ask them for the numbers, or offer the light projections build.

### Light projections build walkthrough

Run only when the pitch owner opts in to projections and does not have the numbers ready. The skill walks them through a simple bottom-up model. Do not use top-down TAM math for this. Bottom-up is what a Finance judge will actually score.

Ask in this order:

1. **Unit definition.** What is one paying unit for this business. Options: one customer, one member, one seat, one project, one delivery, one order.
2. **Price per unit.** What does one unit cost the customer per month, per project, or per one-time purchase. Use the actual number, not a range.
3. **Sales cycle.** How long does it take to close one unit from first contact to first payment. Days, weeks, months.
4. **Starting position.** How many units are currently paying today. Zero is a valid answer for pre-revenue.
5. **Realistic monthly add rate.** How many new paying units can the pitch owner add per month starting from month one, given their current distribution and capacity. Ask for the honest number, not the ambitious one.
6. **Churn if applicable.** For recurring revenue, what percentage of units cancel per month. If unknown, use 5 percent per month as a placeholder and flag it as assumption.
7. **Ramp assumption.** Does the monthly add rate grow, stay flat, or dip in the first three months. Most honest pre-revenue answers are "stay flat for the first three months, then grow if we close two channel partnerships." Capture the qualifier.

Then compute the twelve-month projection month by month, showing the working. Present it back to the pitch owner as:

- Monthly recurring revenue at month 3, month 6, month 9, month 12.
- Total revenue over the twelve months.
- The two or three explicit assumptions the projection depends on (add rate, churn, ramp trigger).
- One line naming the biggest risk to the projection.

The pitch owner reviews the numbers and either accepts them, adjusts an assumption, or declines to use them. If they accept, the numbers get saved to `the-ask.md` and to `stat-library.md` for reuse. The deck slide 8 and the one-page overview render the projection with the assumptions visible, because a projection without stated assumptions is what makes finance judges skeptical.

### Do not do these on projections

- Do not present a projection without the assumptions that produced it. Every projection slide names its inputs.
- Do not use top-down "1 percent of the TAM" math. Finance judges have seen it and will discount it.
- Do not smooth churn to make the numbers look better. If churn is unknown, say so.
- Do not project past twelve months on the deck unless the venue rubric asks for twenty-four or thirty-six months. Then extend, using the same bottom-up model.

---

## Voice enforcement protocol

Apply the pitch owner's declared rules. Zero tolerance where they said zero. Run programmatic scans on every produced file:

```bash
grep -c "<banned char>" file.md
grep -ci "<banned word>" file.md
```

In addition, run a general AI-tell scan on every draft, regardless of what was declared:

- Sentence-length variance. Three sentences in a row of near-identical length triggers a rewrite flag.
- Formulaic openings. Ban "I'm excited to," "in today's fast-paced world," "let's dive in," "let me tell you a story."
- Contrast formulas. Ban "not just X, but Y" unless the pitch owner has explicitly asked for it.
- Summary endings. Ban "in conclusion," "to sum up," and any close that restates instead of asks.
- Generic empathy. Ban "I know it is hard" unless immediately followed by a specific detail.
- Cadence flattening. Flag paragraphs where every sentence follows the same rhythm.

Report the specific offending sentences with a rewrite suggestion in the pitch owner's voice.

---

## Protected phrases enforcement

Use phrases from `protected-phrases.md` exact. Do not paraphrase, shorten, or smooth them. Do not force one in where it does not belong.

---

## Workflow, six phases

### Phase 1: Scope the opportunity

1. Read the actual application form, RFP, or program requirements. Do not work from memory. If the user has not uploaded it, ask for the file or a URL.
2. Extract the hard requirements: character limits per answer, video length and format, deck slide cap, one-pager format, required upload sections, deadline, live pitch date, judging rubric, judge composition or venue lens.
3. List what the pitch owner must submit that only they can produce: factual business fields, videos, logo, demographic fields, certifications.
4. List what this skill can produce fully: narrative answers, scripts, one-pager, deck, judge Q&A prep, submission checklist.

### Phase 1.5: Deliverable menu

Nothing drafts until the pitch owner approves the menu. This step exists to save tokens and prevent unwanted work.

Read the opportunity requirements from Phase 1. For each possible deliverable, mark it REQUIRED, OPTIONAL, or SKIP based on what the application actually asks for.

Present the menu in a table with three columns: deliverable, status per the application, token cost. The token cost column uses three tiers, so the pitch owner can budget:

- **Low.** Reuses upstream language. Application answers, 3-minute highlight (built off the 5-minute), one-pager, submission checklist, cold-open teaser.
- **Medium.** Requires original drafting. 5-minute script, deck build with pptxgenjs, judge Q&A bank.
- **High.** Runs a subagent. Skeptical-judge subagent read across four hostile lenses, hostile-founder trip-up scan.

Example menu:

| Deliverable | Status | Token cost |
|---|---|---|
| Application narrative answers | REQUIRED | Low |
| 5-minute pitch script | OPTIONAL | Medium |
| 3-minute highlight | SKIP | Low (reuses 5-min spine) |
| One-page overview PDF | REQUIRED | Low |
| 10-slide pitch deck | REQUIRED | Medium |
| Projected revenue build | REQUIRED (finance-heavy room) | Medium |
| Judge Q&A prep | OPTIONAL | Medium |
| Skeptical-judge subagent read | OPTIONAL | High |
| Cold-open teaser | OPTIONAL | Low |
| Rehearsal schedule | OPTIONAL | Low |
| Submission checklist | REQUIRED | Low |

The pitch owner reviews the menu and either approves as-is or edits. Edit means: change any OPTIONAL to include or skip, and confirm SKIP items are actually not wanted. REQUIRED items cannot be skipped, because the application requires them.

Once the pitch owner approves the menu, the skill only drafts what is on the approved list. Anything marked SKIP does not get drafted. This is where token savings land.

### Phase 2: Clarify with the pitch owner

Before drafting, run one round of clarifying questions covering the deliverables that are on the approved menu:

1. **Videos.** If a video is on the menu, how is the pitch owner handling recording. Options: I write time-coded scripts and they record before the deadline. Already recorded, links only. Defer videos.
2. **Business facts.** How to handle factual form fields. Options: they provide numbers now, I draft from what is knowable and flag gaps, they fill those fields themselves.
3. **Assets.** Do they have a logo, headshot, product visuals in a folder I can read, or should I use graphic elements only.

Do not skip this step. It prevents wasted rewrites.

### Phase 3: Draft written deliverables

Produce in this order, because each downstream piece reuses upstream language:

1. **Application narrative answers** first. They force the tightest positioning and get reused everywhere. Verify character limits programmatically. Label every answer with `(NNN char limit: XXX used)`.
2. **5-minute pitch script** next, built from the answers plus the deck outline. Time-coded by beat, retake-friendly clips, energy cues per beat, each beat mapped to a specific deck slide.
3. **3-minute highlight script** as a sharper cut of the same spine.
4. **One-page overview** built from the same positioning. Almost always required: problem, solution, target customer, revenue model, current stage.

### Phase 4: Design the deck

Build the deck last so it inherits final positioning.

- Slide count matches the opportunity's cap. Default cap is 10 if none stated.
- Build with pptxgenjs. Export to PDF via LibreOffice using a fontconfig alias if the target font is unavailable in the render environment.
- Voice rules apply to every line of slide copy.
- Charts built with matplotlib in the pitch owner's palette on transparent backgrounds.
- The deck must work two ways: as a pre-recorded video pitch (with a speaker note on any slide where a live product demo cut belongs) and as a standalone in-person deck where the slide copy carries the argument alone.

Default 10-slide structure, adjustable:

1. Studio or company intro. Calm, brand-native. Not the hook.
2. Hook. One line that sets up the problem emotionally or diagnostically.
3. Problem. Named. Use a protected framing if it fits, plus data cards. Cite sources.
4. Target customer. Specific descriptors, not a demographic.
5. Solution. Product definition, then three feature blocks with "when" tags (before, during, after).
6. How it works. Walkthrough of the core moment. Before, During, After.
7. Market opportunity. Growth chart, one closing line, sources cited.
8. Business model. Pricing card, proof of current revenue if any, one line on the roadmap. Optional projections card that renders when the venue requires projections or the pitch owner opts in. The projections card shows MRR or revenue at month 3, 6, 9, 12, plus the two or three explicit assumptions behind the numbers. If the pitch owner waived projections, this slide carries a small "projections withheld" flag instead of a card.
9. Why it wins. Differentiation bullets plus a community, scale, or defensibility line.
10. Founder and ask. Founder photo, statement, single funds priority line, name and title.

### Phase 5: Consistency audit and voice-fidelity QA

**Consistency audit.** If the user has multiple source docs from different points in the project's evolution, check for Version A / Version B splits. Common split points:

- Pricing (older multi-tier vs newer focused offer).
- The ask (general vs specific dollar amount with breakdown).
- Market and problem stats (older figures vs newer figures).
- Positioning (broader story vs narrow-first).

Name the split plainly, recommend one version as canonical, align only with the user's explicit yes.

**Voice-fidelity QA.** Programmatic scan across every produced file, plus the AI-tell scan from the enforcement protocol. Verify protected phrases present and exact where they belong.

### Phase 6: Rehearsal package

- **Teleprompter version** of the scripts. Spoken text only, no stage directions, sized for reading.
- **Slide cue sheet** mapping each script beat to the deck slide on screen.
- **Recording-day checklist**. Camera at eye level, audio check, screen text readable at 720p, two takes per beat minimum, water and rest, retake by beat not by full pass.
- **Judge Q&A bank** (see Advanced Protocols).
- **Submission checklist** with DONE, YOU, SUGGESTED markers per form field.

---

## Deliverable specs

### Application narrative answers

- Character limits are hard. Verify programmatically.
- Label every answer with `(NNN char limit: XXX used)`.
- Reuse the same lines that appear verbatim in the deck and one-pager for one coherent voice across materials.

### Pitch scripts

- Pacing budget: 150 words per minute conversational. A 5-minute script lands between 620 and 720 words spoken with pauses. A 3-minute highlight lands between 300 and 420 words.
- Beat structure with timecodes. Each beat is a discrete recordable clip. One breath, one idea per line.
- Include an energy cue per beat (steady, lift, land slow, warm, matter-of-fact, direct eye contact).
- Map each beat to a specific deck slide by number.
- End on the ask. No recap. No thank-you tag.

### One-page overview

- Letter size, one page hard cap.
- Section headers: THE PROBLEM, THE SOLUTION, TARGET CUSTOMER, REVENUE MODEL, CURRENT STAGE. Optional section: PROJECTIONS. This section renders when the venue requires projections or the pitch owner opts in. Format: MRR or revenue at month 3, 6, 9, 12, plus one line naming the two or three assumptions the projection depends on. If the pitch owner waived projections, this section does not render and the "projections withheld" flag is captured only in decisions.md, not on the one-pager itself.
- Brand header and footer bands as declared in `brand-style.md`.
- Body 8.4 to 9.0 pt serif, tight leading, one page hard cap.
- Trademark protected phrases where they appear.
- Built with reportlab and a serif font with wide glyph coverage (e.g., DejaVu Serif) for reliable rendering of ™ and →.

### Pitch deck

- Modular helpers: eyebrow with dot, card with accent bar, chip with dot, callout box with icon.
- Alternating dark and light backgrounds for rhythm, with a running header and a footer with page number on every slide.
- Feathered photo effect for editorial slides: build the photo as a PNG with a soft alpha-gradient on the inner edge so it blends into whatever slide background sits behind it, no hard rectangle frame required.
- Speaker note on any slide where a live product demo cut belongs, phrased for both video and in-person versions.
- Remove AI-generation sparkle marks from stock images before shipping (crop or clean patch).

### Judge Q&A prep

Organize by lens:

- **Business**: what problem, why now, who buys.
- **Finance**: revenue today, pricing, path to profitability, use of funds, unit economics, projected revenue at month 12 and month 24, the assumptions behind the projections, sales cycle length, churn if recurring, biggest risk to the projection. If the pitch owner waived projections, include the rehearsed "we do not have projections yet because ..." answer with the specific reason the pitch owner provided.
- **Marketing**: positioning, distribution, competitive framing.
- **Technology**: defensibility, moat vs generic tooling, what is actually built.
- **Community or venue-specific**: the impact question the judges in this specific room will ask.
- **Founder credibility**: why you.

Include the honest "what is not built yet" answer. Priority-drill the five most likely questions at the top.

---

## Reusable assets across pitches

Some assets outlive any single pitch. Keep them at a library root, not in the project folder, so the next pitch starts with them loaded:

- `voice-rules.md`
- `protected-phrases.md`
- `brand-style.md`
- `story-patterns.md`
- `stat-library.md` (Advanced Protocols)
- `testimonial-library.md` (Advanced Protocols)
- `venue-briefs/<venue-name>.md`
- `room-lenses.md`
- `asks/<venue-name>.md`

The project folder holds only what is specific to that opportunity.

---

## Advanced protocols

Everything below is what turns this skill from "helps me pitch once" into "compounds across every pitch I do."

### Venue and judge intel

Before drafting anything, research and record:

- Who is on the panel or in the room. Names, roles, past companies, publicly stated priorities.
- Past winners at this venue. What did their pitch look like. What did they get.
- The venue's cultural lens. Community impact, VC math, workforce development, chamber civic focus, industry-specific expertise, grant compliance.
- Any judging rubric published or implied. Criteria and weights.

Save as `venue-briefs/<venue-name>.md` and re-open it for any future pitch to the same venue.

### Stat library

A living file at `stat-library.md`. Every stat the pitch owner has ever cited, structured as:

- The stat as spoken.
- Source with URL if available.
- Date last verified.
- Where the pitch owner has used it before.

Consult this file before citing any number. Refuse to cite a stat older than twelve months without prompting for a re-check. Update the file whenever a new stat gets cited.

### Story pattern palette

A library at `story-patterns.md` of named narrative frames the pitch owner has used successfully. Each entry contains:

- Frame name.
- Beat structure (opening, tension, pivot, close).
- One example line in the pitch owner's voice.
- Which venues it landed well at.

Pick a frame from the palette before writing the pitch, rather than inventing structure.

### Room-lens adaptation matrix

Same content delivered differently by venue type. Saved at `room-lenses.md`:

- **VC round**: lead with market and moat, quantify unit economics, minimize community lens.
- **Grant application**: lead with community outcome, quantify impact per dollar, minimize valuation talk.
- **Pitch competition**: lead with the emotional hook and a clear ask, balance market and impact.
- **Accelerator**: lead with team, traction, learning velocity, and coachability.
- **Chamber or civic room**: lead with local economic impact and named local partnerships.
- **Workshop or trade audience**: lead with a specific problem in their day, promise a specific outcome.

Update the matrix after each pitch based on what landed.

### Countdown-to-pitch rehearsal schedule

Keyed off the live pitch date. Generate a personalized schedule:

- T-14: full deck cold, all beats spoken with no notes.
- T-10: judge Q&A drill against the top ten predicted questions.
- T-7: record a full run-through and watch it back.
- T-5: script rehearsal for the top three hardest beats.
- T-3: dress rehearsal in the outfit planned for the stage.
- T-2: two runs at normal speed, one at 90 percent speed to catch mumbles.
- T-1: rest, light stretching, no fresh rewrites.
- T-0: warm-up routine, arrive early, one calm read of the opening beat.

Save as `rehearsal-schedule.md` in the project folder.

### Post-pitch capture

Within 60 minutes of finishing, prompt the pitch owner to log:

- Exact questions asked, verbatim if remembered.
- What landed. What stumbled.
- Promises made to follow up, with names and next steps.
- One thing to change next time.
- Any new stat, framing, or story that emerged during the pitch.

Save as `post-pitch/<venue-name>-<date>.md`. Feed reusable material back into `stat-library.md`, `story-patterns.md`, and the judge Q&A bank.

### Ask calibration

Scale the ask by venue type:

- Micro chamber, community grant: $500 to $5,000.
- Regional competition, small pilot: $5,000 to $25,000.
- Accelerator, mid-scale grant, brand pilot: $25,000 to $100,000.
- Angel round, seed round: $100,000 to $500,000.
- Series A or larger institutional: $500,000 and up.

Every ask includes a line-item breakdown. Every line ties to a measurable outcome. Save a copy at `asks/<venue-name>.md` for reuse and pattern recognition.

### AI-tell scan beyond the banned list

Run on every draft:

- Compute average and standard deviation of sentence lengths per paragraph. Flag paragraphs with low variance.
- Detect three or more consecutive sentences with the same opening structure.
- Detect "not just X, but Y" contrast formulas.
- Detect uniform paragraph length across a document. Human prose has rhythm shifts.
- Detect summary endings: paragraphs whose last sentence restates the first with softer verbs.

Report specific offending sentences with a rewrite suggestion in the pitch owner's voice.

### Skeptical-judge subagent read

Before shipping the final package, run the deck and scripts through a subagent playing a hostile judge. Run once per lens:

- Hostile finance judge: scores clarity of unit economics, use of funds, path to profitability.
- Hostile technology judge: scores defensibility, what is actually built vs on the roadmap, moat against generic tooling.
- Hostile community or impact judge: scores real outcomes vs vibes, specificity of who benefits.
- Hostile skeptical founder: reads the whole pitch and names the one thing they would ask that would trip you up.

Each returns a score out of 30 (clarity 10, evidence 10, voice fit 10) plus one rewrite of the weakest sentence.

### Version and decisions log

Every project gets `decisions.md` at the project root, updated as decisions land:

- Which version of the pitch is canonical, and when it became canonical.
- Options considered and rejected, with reasons.
- Protected phrases confirmed or added mid-project.
- Visuals tried and dropped.
- Any stat or number swapped, with the reason.

Prevents version splits from happening twice. Gives the pitch owner a paper trail.

### One-slide cold-open teaser

Every finished pitch package includes a single-slide visual designed to be shared alone in a DM or email before the full deck is ever opened:

- The hook line, alone.
- Product and pitch owner name.
- One image or gradient in the brand palette.
- One line saying what the reader gets by asking to see more.

Save as `[product]-teaser.png` alongside the deck files.

### Testimonial and proof library

A living file at `testimonial-library.md`. Every quotable moment the pitch owner has captured from clients, users, partners, or press, structured as:

- The quote, verbatim.
- Attribution with a permission flag.
- The context (what was happening, what problem it speaks to).
- Which beat in a pitch it lands hardest at.
- Any restrictions on public use.

Pick quotes from this library to plug into pitches where they strengthen the moment. Never fabricate. Never use one flagged as private.

---

## Anti-patterns, do not do these

- Do not start writing before the application requirements and the pitch owner's standards files are on the table.
- Do not draft answers without verifying character limits programmatically.
- Do not paraphrase a protected phrase.
- Do not blend versions when sources conflict. Name the split, pick canonical, align.
- Do not use price euphemisms.
- Do not end a script on a recap or a thank-you tag.
- Do not ship without a voice-fidelity scan and an AI-tell scan.
- Do not silently substitute fonts. Set the target font in the .pptx and name the render stand-in in the delivery notes.
- Do not embed AI-generation sparkle marks. Remove them before shipping.
- Do not exceed the application's slide cap.
- Do not fabricate a testimonial, a stat, or a partnership.
- Do not skip the post-pitch capture. Every pitch feeds the library.

---

## Delivery checklist

Before shipping any pitch sprint:

- Voice rules loaded and enforced. Programmatic scan is zero on every banned character and word.
- AI-tell scan clean or specifically waived by the pitch owner.
- Protected phrases present exact where they belong.
- Character limits verified programmatically on every capped answer.
- Deck slide count at or under the application cap.
- One-pager fits on one page.
- Scripts under their time caps at 150 words per minute delivery.
- Consistency across every deliverable: same positioning, same pricing, same ask, same stats.
- Stat library updated with any new number cited.
- Story palette updated with any new frame used.
- Skeptical-judge subagent read completed, weakest sentences rewritten.
- Venue brief filed.
- `decisions.md` reflects the final canonical version.
- Submission checklist marked.
- Cold-open teaser saved.
- Rehearsal schedule generated with dates.

---

## Notes for the pitch owner installing this skill

This skill assumes you keep a library root somewhere on your machine (a folder, a synced drive, wherever) that holds your voice-rules, protected phrases, brand style, story palette, and the growing stat and testimonial libraries. The skill reads and updates those files as you pitch. Your first pitch after installing will fill in blanks. Every pitch after that compounds off the last one.
