# Setting this project up on another computer

Plain steps for a computer that has never seen this project. Works on Windows,
Mac and Linux. Nothing here depends on one machine or one folder location.

Snapshot date: 2026-12-14.

---

## 1. Where everything lives

| What | Where | Notes |
|---|---|---|
| All code, documents and state analyses | GitHub, `https://github.com/ai-education-research/state-ai-policy-field-guide` | Public repository |
| All 69 primary source PDFs and web captures | Same GitHub repository, `resources/` folder | 146 MB, already included |
| The live website | `https://ai-education-research.github.io/state-ai-policy-field-guide/` | Short link `bit.ly/K-12AIFieldGuide` |
| Claude's working notes | Same repository, `claude-memory/` folder | Copy into Claude by hand, see step 5 |
| Google Drive | Not used | No file in this project is large enough to need it |
| Data outside the project folder | None | The project is fully self contained |
| Files you make by hand | `.claude/settings.local.json` | Optional, see step 6 |

There are no repositories nested inside this one, so nothing extra needs
downloading.

---

## 2. Programs you need

| Program | Version used | Needed? |
|---|---|---|
| Git | any recent | Required |
| Node | 22.20.0 | Required |
| pnpm | 11.18.0 | Required, this project uses pnpm and not npm |
| GitHub CLI (`gh`) | any recent | Optional, makes signing in easier |
| Python | 3.14.3 | Optional, only for the old v1 map check in `CLAUDE.md` |

Install Node from `https://nodejs.org`. Then install pnpm by running
`npm install -g pnpm`.

---

## 3. First time on Windows, using PowerShell

Run these one at a time.

Let Windows handle long file names.

```powershell
git config --global core.longpaths true
```

Keep line endings as the project stores them. This one matters. Without it the
site builds without any error but colours the map wrongly.

```powershell
git config --global core.autocrlf false
```

Sign in to GitHub.

```powershell
gh auth login
```

Keep your real email out of the public history.

```powershell
git config --global user.name "gsidaard-byte"
```

```powershell
git config --global user.email "gsidaard-byte@users.noreply.github.com"
```

Download the project.

```powershell
git clone https://github.com/ai-education-research/state-ai-policy-field-guide.git
```

Install what the site needs.

```powershell
cd state-ai-policy-field-guide\policy-guide-web; pnpm install
```

---

## 4. First time on Mac or Linux, using Terminal

Keep line endings as the project stores them.

```bash
git config --global core.autocrlf input
```

Sign in to GitHub.

```bash
gh auth login
```

Keep your real email out of the public history.

```bash
git config --global user.name "gsidaard-byte"
```

```bash
git config --global user.email "gsidaard-byte@users.noreply.github.com"
```

Download the project.

```bash
git clone https://github.com/ai-education-research/state-ai-policy-field-guide.git
```

Install what the site needs.

```bash
cd state-ai-policy-field-guide/policy-guide-web && pnpm install
```

---

## 5. Give Claude its notes back

The project's notes are in the `claude-memory/` folder. Claude keeps its own
notes in a folder named after wherever the project sits on that computer, so
the name is different on every machine.

The simplest way is to open Claude Code in the project folder and say:

> Get the latest from GitHub

Claude will copy the notes into the right place for that computer. If the same
note already exists and differs, Claude will ask you which one to keep.

---

## 6. Files to make by hand

Only one, and it is optional.

`.claude/settings.local.json` holds the list of commands you have allowed
Claude to run on that computer. It is deliberately kept off GitHub because it
is different on every machine. You do not need to create it. Claude builds it
as you approve things.

There are no passwords, keys or hidden settings files in this project.

---

## 7. Check that it worked

Build the site.

```bash
cd policy-guide-web && pnpm bundle
```

Then run the check that proves the state data loaded correctly. This is the
single most important check in the project.

```bash
node -e "const c=require('./src/generated/content.json');const t={};c.states.forEach(s=>t[s.posture]=(t[s.posture]||0)+1);console.log(JSON.stringify(t))"
```

It must print exactly this.

```
{"mandate":10,"guidance":32,"absent":6,"pending":4}
```

If it prints `{"guidance":52}` instead, the line ending setting in step 3 was
missed. Fix the setting, delete the folder, and clone again. The build gives no
error when this goes wrong, which is why this check exists.

### Tidy up after the check

Building stamps the current time into the files it writes, so afterwards git
will show four files as changed.

```
docs/index.html
policy-guide-web/bundle.html
policy-guide-web/release/index.html
policy-guide-web/src/generated/content.json
```

Only the timestamp is different. The actual content is identical. Throw the
rebuild away so you do not republish the site for no reason.

```bash
git checkout -- docs policy-guide-web
```

---

## 8. Before you publish anything

The website is served from the `docs/` folder. Pushing any change inside
`docs/` puts it on the public internet within seconds. Pushing changes anywhere
else does not touch the live site.

Always run the check in step 7 before pushing anything in `docs/`.
