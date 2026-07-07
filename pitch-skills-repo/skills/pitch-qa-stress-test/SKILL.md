---
name: pitch-qa-stress-test
description: Judge and audience Q&A stress-testing for any pitch. Builds a Q&A bank organized by judge lens (business, finance, marketing, technology, community, founder credibility), runs an interactive drill mode where questions are fired one at a time and answers are scored, and runs a hostile-judge subagent read across four skeptical roles with rewrites of the weakest sentences. Works for pitch competitions, investor rounds, accelerator interviews, grant panels, chamber pitches, and any live Q&A situation. Trigger on "stress-test my pitch", "judge mode", "drill me on my pitch", "hit me with hard questions", "practice Q&A", "what will judges ask", "build my Q&A bank", "hostile Q&A", "prep for judges", "quiz me on my pitch", "run a Q&A drill".
---

# Pitch Q&A Stress-Test

A focused workflow for hardening a pitch against hostile judge or audience questions. This is not a full pitch-preparation flow. It assumes the pitch already exists (or the pitch owner can describe it) and turns it into a Q&A bank, an interactive drill, and a hostile-judge read.

---

## When to use

Trigger on any of:

- "stress-test my pitch"
- "judge mode" or "drill me" or "quiz me"
- "hit me with hard questions" or "hostile Q&A"
- "practice Q&A" or "prep for judges"
- "what will judges ask"
- "build my Q&A bank"
- "run a Q&A drill"

Do not trigger for general pitch writing, deck building, or one-pager work.

---

## Inputs to gather before starting

Ask the pitch owner these four things. Do not skip.

1. **The pitch itself.** The deck, the one-pager, the application answers, or a plain-language description of the product and the ask. If they have files in the folder, offer to read them.
2. **The venue.** Competition, VC round, accelerator, grant, chamber, workshop, industry conference. Different rooms ask different questions. Note the judge composition or audience makeup if known.
3. **Voice rules and protected phrases** if they have them. Look for `voice-rules.md` and `protected-phrases.md` at the library root. If missing, ask the pitch owner to state their must-follow rules for language, banned characters, and phrases that must appear exact.
4. **Which mode.** Ask them to pick one, or offer all three:
   - **Bank mode**: write a full Q&A prep document.
   - **Drill mode**: fire one question at a time, they answer, I score and rewrite the weakest sentence.
   - **Hostile-read mode**: run subagents in four hostile-judge roles and return scores plus rewrites.

---

## Q&A framework, six lenses

Organize every Q&A bank and every drill session around these lenses. Weight the mix by venue.

- **Business**: what problem, why now, who buys, market size, category.
- **Finance**: revenue today, pricing, path to profitability, use of funds, unit economics, gross margin, valuation if raising.
- **Marketing**: positioning, distribution, competitive framing, brand voice, go-to-market motion.
- **Technology**: defensibility, moat against generic tooling or a well-funded competitor, what is actually built vs on the roadmap, data privacy.
- **Community or venue-specific**: the impact question this specific room will ask. Workforce development, equity, local economy, industry vertical, mission alignment.
- **Founder credibility**: why you, why this problem, what you learned from failures, how you handle disagreement.

Venue weight guidance. The numbers are how many questions to include per lens in a balanced bank of twelve.

- VC round: business 3, finance 3, marketing 2, technology 2, community 0, founder 2.
- Grant application: business 2, finance 2, marketing 1, technology 1, community 4, founder 2.
- Pitch competition: business 2, finance 2, marketing 2, technology 2, community 2, founder 2.
- Accelerator interview: business 2, finance 2, marketing 1, technology 2, community 1, founder 4.
- Chamber or civic room: business 2, finance 1, marketing 1, technology 1, community 4, founder 3.
- Industry conference: business 2, finance 1, marketing 2, technology 3, community 1, founder 3.

Adjust based on what the pitch owner knows about the actual panel.

---

## Answer format spec

Every prepared answer must:

- Land in 20 to 35 seconds spoken, which is roughly 50 to 90 words at 150 words per minute.
- Answer the question asked before bridging anywhere else.
- Include one concrete number, name, or example wherever possible.
- End declaratively. No trailing question. No upward-inflection close.
- Honor the pitch owner's voice rules. Zero tolerance on their declared banned characters and words.
- Use protected phrases exact where relevant.

For any question where the honest answer is "we have not built that yet," follow this three-move structure:

1. Name the thing plainly.
2. Say why it is not built yet. Scope discipline, sequencing, resource constraint.
3. State what would trigger building it. A customer count, a revenue milestone, a specific partnership.

Do not soften. Do not say "we are excited to." Do not apologize.

---

## Bank mode

Produce a written Q&A prep document. Contents:

1. **Priority-drill section at the top**: the five hardest questions the pitch owner is most likely to face, marked "rehearse these first." These are usually the finance questions in a VC room, the impact questions in a grant room, the technology moat questions in a competition, and the "why you" question anywhere.
2. **Delivery notes for the pitch owner** (see below).
3. **Questions organized by lens**, weighted per the venue.
4. **Each answer**: 20 to 35 seconds spoken, one concrete detail, ending declaratively.
5. **The honest "what is not built yet" answer**, always included.
6. **One reusable bridge line** for the moment a question comes in that the pitch owner did not prepare for.

Save as `judge-qa-prep.md` in the project folder.

---

## Drill mode, the interactive loop

When the pitch owner says "drill me," "quiz me," "judge mode," or "hit me":

1. Announce the mode. "I will fire one question. You answer out loud or by typing. Then I score." State the venue and lens mix so they know what is coming.
2. Pull one question. Draw from the priority-drill five first, then rotate through lenses. Do not repeat within a session.
3. Wait for the pitch owner's answer. Do not coach until they answer.
4. Score their answer on three axes:
   - **Clarity out of 10.** Did they answer the question asked. Would a stranger understand.
   - **Evidence out of 10.** One concrete number, name, or example, or credible framing if evidence is not available.
   - **Voice fit out of 10.** Did they sound like themselves. Did they honor declared voice rules and protected phrases.
5. Report the total out of 30 with the three sub-scores.
6. Rewrite the weakest sentence of their answer in their voice, one line only.
7. Flag any specific voice-rule violations by phrase, not by category.
8. Offer the next question.

Stop rules:

- Stop after three questions in a row unless the pitch owner asks for more. Rehearsal fatigue produces worse data.
- Stop if the pitch owner scores below 20 on two questions in a row. Regroup with a shorter reset before continuing.
- Stop on request. Always.

---

## Hostile-read mode

Run four subagents, one per lens. Each gets the pitch package plus this role prompt shape:

- **Hostile finance judge.** "You are a skeptical CFO. Read the pitch and score its unit economics, use of funds, pricing, and path to profitability. Score clarity out of 10, evidence out of 10, voice fit out of 10. Report the total out of 30. Then name the single weakest sentence about the money, and rewrite it in the pitch owner's voice."
- **Hostile technology judge.** "You are a skeptical CTO. Read the pitch and score its defensibility, what is actually built vs on the roadmap, and its moat against a well-funded generalist competitor. Same 30-point scoring. Name and rewrite the weakest technology sentence."
- **Hostile community or impact judge.** "You are a skeptical program officer at a mission-driven funder. Read the pitch and score whether the claimed community impact is real, specific, and measurable, or whether it is aspirational language. Same scoring. Name and rewrite the weakest impact sentence."
- **Hostile skeptical founder in the room.** "You are a founder in the audience who is thinking sharp questions. Read the pitch and name the single question you would ask that would trip up this pitch owner. Rewrite the answer they should have ready in their voice."

Return a consolidated hostile-read report with the four scores and the four weakest-sentence rewrites.

---

## Delivery notes for the pitch owner

Include these at the top of every bank document and speak them at the start of every drill session:

- Pause before you answer the hard ones. Silence reads as confidence.
- Answer the question asked before bridging.
- End on your line, not on a recap.
- When pushed, do not soften.
- When you do not know a number, say what you do know and commit to the follow-up. A confident "here is what I track and here is what I am still building" beats a guess.
- If a judge names a competitor you have not thought about, say so and ask what they liked about it. Do not fake familiarity.
- If a judge asks a question that has an answer in your deck, answer it, then say the slide number so they can look back. Do not make them feel wrong for asking.

---

## Anti-patterns, do not do these

- Do not write answers that dodge the question.
- Do not stack more than one statistic in a single answer.
- Do not apologize for what is not built. Name it, own it, move.
- Do not use "we are excited to," "at the end of the day," "let me tell you a story," or other stock softeners.
- Do not paraphrase a protected phrase.
- Do not run more than three drill questions in a row without a check-in.
- Do not skip the priority-drill flag on the top five hardest.
- Do not report a hostile-judge score without the specific rewrite of the weakest sentence.
- Do not fabricate a testimonial, a stat, or a partnership to strengthen an answer.

---

## Reusable across pitches

Save every Q&A bank at `judge-qa-prep.md` in the project folder, and copy the six most reusable answers to a library file at `qa-answers-library.md` at the library root. Consult that library before generating a new bank so answers evolve rather than restart.

The library file also holds:

- The bridge line that has worked when the pitch owner got a question they did not prepare for.
- The "what is not built yet" answer that has worked, updated as the product ships.
- Any judge question that showed up twice in different rooms. That is a signal to build a stronger answer once.

---

## Notes for the pitch owner installing this skill

This skill can run standalone or alongside a full pitch-preparation skill. It reads voice rules and protected phrases from files at your library root if you have them, and asks for them if you do not.

For drill mode to work well, you need to actually answer out loud or by typing before I score. Reading my scored rewrite without attempting your own answer first defeats the point. The scoring is only useful when it is scoring your live answer, not your revision of my rewrite.
