# Installing the Pitch Toolkit skills

Two ways in.

## Option 1: Direct `.skill` install (fastest)

1. Go to the `dist/` folder in this repo, or the Releases tab, and download the `.skill` file you want:
   - `pitch-prep-full.skill` for the end-to-end workflow.
   - `pitch-qa-stress-test.skill` for standalone Q&A drilling.
2. Open the downloaded file in Claude Desktop or Cowork. You should see a "Save skill" install button.
3. Click it. The skill installs and is available in your next conversation.
4. Trigger it with any of the phrases listed in the SKILL.md (e.g., "prep my pitch", "drill me on my pitch").

## Option 2: Manual install from source

If you prefer to read the SKILL.md first, or your Claude version does not surface the install button:

1. Read `skills/pitch-preparation/SKILL.md` or `skills/pitch-qa-stress-test/SKILL.md` in this repo.
2. Find your local Claude skills directory. On macOS this is typically inside `~/Library/Application Support/Claude/`, in a `skills/` subfolder. Your version may differ. Check Claude's Settings > Capabilities page for the exact path.
3. Copy the whole skill folder (`pitch-preparation/` or `pitch-qa-stress-test/`) into your local skills directory.
4. Restart Claude. The skill should appear in your capabilities list.

## Set up your library root

Both skills read four files from a library root you keep on your machine. These are the things that make the skill sound like you.

1. Pick a folder to be your library root. Common choice: `~/Documents/Claude/library/`. Any folder works as long as you point the skill at it on first run.
2. Copy the four templates from `templates/` in this repo into your library root:
   - `voice-rules.md`
   - `protected-phrases.md`
   - `brand-style.md`
   - `story-patterns.md`
3. Fill in each template. The prompts inside walk you through what to write.
4. The first time you run a skill, it will ask where your library root is. Point it at the folder you picked. The skill will remember.

Two more library files get created as you use the skill:

- `stat-library.md` fills in as you cite numbers in your pitches.
- `testimonial-library.md` fills in as you capture quotable moments from clients, partners, or press.

You never need to write these two by hand. The skill maintains them.

## Troubleshooting

**The "Save skill" button does not appear.** Your Claude version may not support one-click install for `.skill` files yet. Use Option 2, or check Claude's release notes for the current install path.

**The skill installs but does not trigger.** Confirm you are using one of the trigger phrases listed in the frontmatter of the SKILL.md. Some Claude versions require the skill to be explicitly enabled in Settings > Capabilities after install.

**The skill runs but does not find my voice rules.** On first run it will ask where your library root is. Give it the absolute path (e.g., `/Users/yourname/Documents/Claude/library/`). If you moved your library folder, tell the skill and it will re-map.

**I want to modify the skill for my own workflow.** Fork the repo, edit the SKILL.md file, rebuild the `.skill` archive as a zip of the skill folder, and install your version. See `push-to-github.md` for the fork and edit flow.
