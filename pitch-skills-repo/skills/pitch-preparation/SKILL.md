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

1. **Voice rules.** Look for `voice-rules.md` at the library root. If missing, ask the pitch owner to declare their non-negotiable rules. Common items: banned characters (em dashes, exclamation points, semicolons), banned words or price euphemisms, cadence preferences, ending conventions.

2. **Protected phrases.** Look for `protected-phrases.md`. If missing, ask which phrases must appear exact wherever they belong, without paraphrasing. Trademarks, signature framings, methodology names.

3. **Brand palette and typography.** Look for `brand-style.md`. If missing, ask for hex codes for primary field, dark anchor, light surface, secondary neutral, and accent, plus the display and body font names. Also capture any signature background motif (gradient direction, corner traces, sparkles, none).

4. **Story palette.** Look for `story-patterns.md`. If missing, ask which narrative frames the pitch owner has used before that work in their voice. Common frames: crisis-and-fix, before-and-after, "nobody is building for X", the diagnostic reveal.

Treat these four files as the source of truth. If any of them changes mid-project, regenerate every affected output.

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

### Phase 2: Clarify with the pitch owner

Before drafting, run one round of clarifying questions covering:

1. **Videos.** If required, how are they handling recording. Options: I write time-coded scripts and they record before the deadline. Already recorded, links only. Defer videos.
2. **Deliverable scope.** Which pieces they want me to own: answers, one-pager, deck, scripts, Q&A prep, teaser.
3. **Business facts.** How to handle factual form fields. Options: they provide numbers now, I draft from what is knowable and flag gaps, they fill those fields themselves.
4. **Assets.** Do they have a logo, headshot, product visuals in a folder I can read, or should I use graphic elements only.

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
8. Business model. Pricing card, proof of current revenue if any, one line on the roadmap.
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
- Section headers: THE PROBLEM, THE SOLUTION, TARGET CUSTOMER, REVENUE MODEL, CURRENT STAGE.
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
- **Finance**: revenue today, pricing, path to profitability, use of funds, unit economics.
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
