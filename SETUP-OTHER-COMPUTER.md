# Setting this project up on another computer

Plain steps for a computer that has never seen this project. Works on Windows,
Mac and Linux. Nothing here depends on one machine or one folder location.

Snapshot date: 2026-12-14.

Run the commands one at a time. Each block says which folder you should be in.

---

## 1. Where everything lives

| What | Where | Notes |
|---|---|---|
| All code, documents and state analyses | GitHub, `https://github.com/ai-education-research/state-ai-policy-field-guide` | Public repository |
| All 69 primary source PDFs and web captures | Same repository, `resources/` folder | 146 MB, already included |
| The live website | `https://ai-education-research.github.io/state-ai-policy-field-guide/` | Short link `bit.ly/K-12AIFieldGuide` |
| Claude's working notes | Same repository, `claude-memory/` folder | Copy into Claude by hand, see step 5 |
| Google Drive | Not used | No file here is large enough to need it |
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
| pnpm | 11.18.0 | Required. This project uses pnpm and not npm |
| GitHub CLI (`gh`) | any recent | Optional, makes signing in easier |
| Python | 3.14.3 | Optional, only for the old v1 map check in `CLAUDE.md` |

Install Node from `https://nodejs.org`, then install pnpm.

```
npm install -g pnpm
```

---

## 3. First time on Windows, using PowerShell

Start in whatever folder you keep your projects in.

Let Windows handle long file names. This is the one setting that applies to the
whole computer, and it is harmless.

```
git config --global core.longpaths true
```

Sign in to GitHub.

```
gh auth login
```

Download the project.

```
git clone https://github.com/ai-education-research/state-ai-policy-field-guide.git
```

Go into the project folder.

```
cd state-ai-policy-field-guide
```

Set your name and email **for this project only**. Leaving off the word global
matters, because your EML Studio work uses a different account and these
commands would otherwise change it too. The no-reply address keeps your real
email out of a public history.

```
git config user.name "gsidaard-byte"
```

```
git config user.email "gsidaard-byte@users.noreply.github.com"
```

Go into the website folder.

```
cd policy-guide-web
```

Install what the site needs. This downloads a few hundred megabytes and takes a
few minutes.

```
pnpm install
```

---

## 4. First time on Mac or Linux, using Terminal

Start in whatever folder you keep your projects in.

Sign in to GitHub.

```
gh auth login
```

Download the project.

```
git clone https://github.com/ai-education-research/state-ai-policy-field-guide.git
```

Go into the project folder.

```
cd state-ai-policy-field-guide
```

Set your name and email for this project only, for the same reason as above.

```
git config user.name "gsidaard-byte"
```

```
git config user.email "gsidaard-byte@users.noreply.github.com"
```

Go into the website folder.

```
cd policy-guide-web
```

Install what the site needs.

```
pnpm install
```

---

## 5. Give Claude its notes back

The project's notes are in the `claude-memory/` folder. Claude keeps its own
notes in a folder named after wherever the project sits on that computer, so
that name is different on every machine. That is why the notes are kept in the
repository instead.

Open Claude Code in the project folder and say:

> Get the latest from GitHub

Claude copies the notes into the right place for that computer. If a note
exists on both sides with different wording, Claude asks which to keep.

---

## 6. Files to make by hand

Only one, and it is optional.

`.claude/settings.local.json` holds the list of commands you have allowed Claude
to run on that computer. It is deliberately kept off GitHub because it is
different on every machine. You do not need to create it. Claude builds it as
you approve things.

There are no passwords, keys or hidden settings files in this project.

---

## 7. Check that it worked

From the project folder, go into the website folder.

```
cd policy-guide-web
```

Build the site.

```
pnpm bundle
```

Now run the check that proves the state data loaded correctly. This is the
single most important check in the project.

```
node -e "const c=require('./src/generated/content.json');const t={};c.states.forEach(s=>t[s.posture]=(t[s.posture]||0)+1);console.log(JSON.stringify(t))"
```

It must print exactly this.

```
{"mandate":10,"guidance":32,"absent":6,"pending":4}
```

If it prints `{"guidance":52}` instead, the line endings in your copy are wrong.
That happens only in a copy made before 2026-12-14. Delete the folder and clone
again using step 3 or 4. The build gives no error when this goes wrong, which is
why this check exists.

### Tidy up after the check

Building stamps the current time into the files it writes, so afterwards git
shows four files as changed.

```
docs/index.html
policy-guide-web/bundle.html
policy-guide-web/release/index.html
policy-guide-web/src/generated/content.json
```

Only the timestamp differs. The content is identical. Throw the rebuild away so
you do not republish the site for no reason.

Go back up to the project folder.

```
cd ..
```

Then discard the rebuild.

```
git checkout -- docs policy-guide-web
```

---

## 8. If you already have an older copy on this computer

A copy downloaded before 2026-12-14 was made before the line ending protection
existed. On Windows that copy may hold the wrong line endings, and pulling the
latest will not repair them. The site would still build, and the map would still
be wrong.

The fix is to delete that folder and clone again using step 3.

---

## 9. Before you publish anything

The website is served from the `docs/` folder. Pushing any change inside `docs/`
puts it on the public internet within seconds. Pushing changes anywhere else does
not touch the live site.

Always run the check in step 7 before pushing anything in `docs/`.
