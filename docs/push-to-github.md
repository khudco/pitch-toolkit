# Push this repo to GitHub

For the repo owner (you, Kalilah). One-time setup, then a quick push flow whenever you update.

## One-time setup

### 1. Create the repo on GitHub

Log into GitHub, click **New repository**, name it something clean like `pitch-toolkit`, add a short description, choose **Public** if you want people to find and install it, or **Private** if it is only for a small group. Do not initialize with a README, LICENSE, or .gitignore. This repo already has those.

### 2. Move this folder to where you keep code

The scaffolding lives in `~/Documents/Claude/Projects/BBOP Pitch/pitch-skills-repo/`. Move it to wherever you keep code repos (many people use `~/Documents/GitHub/` or `~/Code/`). The BBOP Pitch folder is for the BBOP application. This is a shareable toolkit and deserves its own home.

```bash
mv "/Users/kalilahhudson/Documents/Claude/Projects/BBOP Pitch/pitch-skills-repo" ~/Documents/GitHub/pitch-toolkit
cd ~/Documents/GitHub/pitch-toolkit
```

### 3. Initialize git and push

```bash
git init
git branch -M main
git add .
git commit -m "Initial release: pitch-prep-full and pitch-qa-stress-test"
git remote add origin https://github.com/YOUR-USERNAME/pitch-toolkit.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

You are live. The repo is public (or private) at `https://github.com/YOUR-USERNAME/pitch-toolkit`.

### 4. Cut a release with the .skill files attached

Releases are how you give people a direct download link for the `.skill` files without them cloning the whole repo.

1. On GitHub, go to your repo, click **Releases**, then **Draft a new release**.
2. Tag it `v1.0.0`.
3. Title: `Pitch Toolkit v1.0.0`.
4. Description: paste your changelog for this release. First one is easy: "Initial public release. Two skills: pitch-prep-full and pitch-qa-stress-test."
5. Under **Attach binaries**, drag in `dist/pitch-prep-full.skill` and `dist/pitch-qa-stress-test.skill`.
6. Click **Publish release**.

The `.skill` files are now downloadable at direct URLs. Share those URLs on your site, in DMs, or wherever.

## Update flow (whenever you change a skill)

1. Edit the SKILL.md source file in `skills/`.
2. Rebuild the `.skill` archive:

```bash
cd skills/pitch-preparation
zip -r ../../dist/pitch-prep-full.skill .
cd ../..
```

Or use Python if `zip` gives you file-lock trouble on macOS iCloud folders:

```bash
python3 -c "
import zipfile, os
src='skills/pitch-preparation'; out='dist/pitch-prep-full.skill'
if os.path.exists(out): os.remove(out)
with zipfile.ZipFile(out,'w',zipfile.ZIP_DEFLATED) as z:
    for root,_,files in os.walk(src):
        for f in files:
            full=os.path.join(root,f); rel=os.path.relpath(full,src)
            z.write(full, rel)
print('built', out)
"
```

3. Bump the version in the SKILL.md frontmatter.
4. Commit and push:

```bash
git add .
git commit -m "vX.Y.Z: short note on what changed"
git push
```

5. Cut a new Release on GitHub with the updated `.skill` files attached.

## Optional: add a landing page

If you plan to share the toolkit publicly, GitHub Pages gives you a free landing page. Turn it on in **Settings > Pages**, pick the `main` branch and `/docs` folder, and GitHub will serve the docs as a static site. A minimal `docs/index.md` with a short pitch and download links is enough to start.

## Optional: register with a plugin marketplace

If Anthropic or a third party runs a plugin marketplace where users browse and install skills, you can submit yours there for wider distribution. Marketplaces change often. Check current documentation for the submission flow.
