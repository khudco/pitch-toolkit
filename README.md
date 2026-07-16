# Pitch Toolkit

Two Claude skills for preparing and stress-testing pitches. Built for founders, consultants, and studio owners who pitch often and want a repeatable workflow that respects their voice.

Author: [Kalilah Hudson](https://khudco.com), Founder and CEO, KHUD Branding Studio.

---

## What is in this repo

Two skills, distributed as `.skill` files ready to install into Claude Desktop or Cowork:

- **`pitch-prep-full`** — end-to-end pitch preparation. Takes you from reading the application through the recording package and judge Q&A, and maintains reusable assets across pitches so every new one starts from prior work.
- **`pitch-qa-stress-test`** — focused Q&A stress-testing. Builds a Q&A bank organized by judge lens, runs an interactive drill mode, and runs a hostile-judge subagent read across four skeptical roles.

You can install both, or one, or the other. `pitch-qa-stress-test` works standalone. `pitch-prep-full` covers the same Q&A protocol inside its broader workflow.

Repo layout:

```
skills/                          source SKILL.md files, human-readable
  pitch-preparation/SKILL.md
  pitch-qa-stress-test/SKILL.md
dist/                            prebuilt .skill archives, one-click install
  pitch-prep-full.skill
  pitch-qa-stress-test.skill
templates/                       starter files for your library root
  voice-rules.md
  protected-phrases.md
  brand-style.md
  story-patterns.md
docs/
  installing.md                  install walkthrough for end users
  push-to-github.md              for repo owners updating the repo
```

---

## Install

The fastest path:

1. Download the `.skill` file you want from the `dist/` folder in this repo. Use the raw file link on GitHub or a release page.
2. Open the file in Claude Desktop or Cowork. Click **Save skill**.
3. The skill is now available. Trigger it with any of its keywords (see the SKILL.md for each).

Full walkthrough with screenshots and troubleshooting: [docs/installing.md](docs/installing.md).

If you use Claude Code from the terminal, install with `claude mcp` in an interactive session.

---

## Set up your library root

Both skills read four files from a library root you keep on your machine. These are the things that make the skill sound like you.

- `voice-rules.md` — your non-negotiable writing rules (banned characters, banned words, cadence).
- `protected-phrases.md` — trademarks, methodology names, signature framings that must appear exact.
- `brand-style.md` — palette hex codes, display and body font, background motif.
- `story-patterns.md` — narrative frames you have used before that work in your voice.

Blank templates with prompts are in [`templates/`](templates/). Copy them into a folder you keep for personal Claude files (many people use `~/Documents/Claude/library/` or a synced folder), then fill them in. The first time you run a skill it will ask for what is missing and offer to save it into these files.

You never ship these files with the skill. They stay with you.

---

## Why these skills exist

I built these because I pitch often and I got tired of starting from a blank page every time. My deck was reset every application. My voice drifted whenever I moved fast. My best answers to hard judge questions lived in my head and disappeared as soon as the pitch was over.

These skills turn a pitch sprint into a workflow that compounds. Every stat you have cited gets a home. Every story frame that landed becomes a reusable pattern. Every hard question a judge asked feeds forward into the next room. Your voice rules and protected phrases enforce themselves on every output.

If any of that sounds useful, install the skills and let me know how they held up. Feedback goes in the Issues tab.

---

## Contributing

If you find a bug, a rewrite, or a protocol worth adding, open an issue with a clear reproduction case. Pull requests welcome for typo fixes and non-controversial protocol additions. For anything that changes the core workflow, open an issue first so we can discuss.

If you fork these to build a version specific to your own voice or venue, go ahead. That is what the templates are for.

---

## License

MIT. See [LICENSE](LICENSE). You can use, modify, and redistribute freely, including commercially. If you build something you are proud of on top of these skills, a link back is appreciated but not required.

---

## Versioning

Skills follow semantic versioning. The frontmatter of each SKILL.md carries the current version. Release notes live in the GitHub Releases tab. If you install version 1.x and later see 2.x, expect a workflow change that may require re-reading the SKILL.md.
