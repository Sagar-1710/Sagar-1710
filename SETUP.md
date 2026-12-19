# Sagar-1710 profile README — setup guide

This guide explains how to put everything in place so the animated README renders correctly on https://github.com/Sagar-1710.

---

## 1. What you need before you start

- A GitHub account with the username **Sagar-1710**.
- A repository named **Sagar-1710** (the same as your username). In GitHub, create a new public repository with that exact name. GitHub treats this as a special profile repository.
- The repository must be public. A private profile repository does not render its README on the profile page.
- A browser and the GitHub web interface. You can do all of this from the browser.

---

## 2. Create the repository

1. Sign in to GitHub.
2. Click the **+** icon in the top-right corner, then **New repository**.
3. Repository name: `Sagar-1710`.
4. Description: optionally "Sagar — AI, vector databases, knowledge graphs, desktop apps & hackathons".
5. Public.
6. Initialize with a README is optional. If you do, that README will be replaced by the one in this guide.
7. Click **Create repository**.

---

## 3. Set up the folder structure

Inside the repository root, create these folders and files:

```
Sagar-1710/
├── README.md
├── SETUP.md
└── .github/
    └── workflows/
        ├── snake.yml
        ├── 3d-contribution-graph.yml
        └── contribution-graph.yml
```

### How to create them

**Option A — from the GitHub web interface**

1. In your repository, click **Add file**, then **Create new file**.
2. Type the file path in the name box, for example `.github/workflows/snake.yml`. GitHub will create the folder for you.
3. Paste the file contents from this guide.
4. Scroll down and click **Commit changes**. Use the default commit message or write your own.

**Option B — from the command line (Git Bash on Windows)**

```bash
# clone your profile repo
git clone https://github.com/Sagar-1710/Sagar-1710.git
cd Sagar-1710

# create the workflow folder
mkdir -p .github/workflows

# write the files (replace <content> with the actual file contents)
cat > README.md <<'EOF'
<file contents>
EOF

cat > .github/workflows/snake.yml <<'EOF'
<file contents>
EOF

cat > .github/workflows/3d-contribution-graph.yml <<'EOF'
<file contents>
EOF

cat > .github/workflows/contribution-graph.yml <<'EOF'
<file contents>
EOF

git add .
git commit -m "feat: add Sagar-1710 profile README and GitHub Actions workflows"
git push
```

---

## 4. Paste the README.md content

The main profile file is `README.md` in the repository root. Replace its entire content with the `README.md` provided in this guide.

Important points in the README:

- Every image uses a `<picture>` tag. GitHub picks the dark or light version automatically. The `<img>` fallback shows the dark version. This keeps the README readable in both modes.
- The README references several external image providers. All of them work in GitHub READMEs because they return SVG or PNG images, not JavaScript.
- Social badges use placeholder URLs. Replace the placeholders in step 7 before sharing the profile publicly.

---

## 5. Turn on GitHub Actions (usually automatic)

GitHub Actions is enabled by default for public repositories. If it is disabled:

1. In the repository, click **Settings**.
2. Scroll to **Actions** and click **General**.
3. Under **Actions permissions**, select **Allow all actions and reusable workflows**.
4. Save.

The workflows use the built-in `secrets.GITHUB_TOKEN`. You do not need to add any extra secrets.

---

## 6. Run the workflows manually the first time

The workflows are scheduled to run daily, but for the first image you should run them by hand.

1. In the repository, click the **Actions** tab.
2. You should see three workflows listed:
   - **Snake Generator**
   - **3D Contribution Graph**
   - **Contribution Graph**
3. Click each one, then click **Run workflow**, then **Run workflow** again on the right.
4. Wait for each run to finish. A green check means success.

This creates three output branches:
- `&root%2Fsnake` (contains `snake.svg`)
- `3d-contribution-graph` (contains `3d-contribution-graph.svg`)
- `activity-graph` (contains `contribution-graph.svg`)

After the first run, the scheduled cron triggers keep the images fresh every day.

---

## 7. Fix the README image references after the first run

The README points to the generated images on their branches. After the first manual run, open the README and check that each external image loads. If an image is blank, wait for the workflow to finish and refresh the README page.

### Social links

The README uses placeholders for the social badges:

- LinkedIn: `https://linkedin.com/in/sagar-1710-placeholder`
- Email: `mailto:sagar@example.com`
- Instagram: `https://instagram.com/sagar-1710-placeholder`

Replace each placeholder with your real link. The badge images themselves are real; only the links are placeholders.

To edit:

1. Open `README.md` on GitHub.
2. Click the **pencil** icon (Edit).
3. Search for `sagar-1710-placeholder` and `sagar@example.com`.
4. Replace with your real URLs.
5. Scroll down, write a commit message, and click **Commit changes**.

---

## 8. Pin the projects in the Projects section

The Projects section uses pinned-repo cards (`github-readme-stats` pin API). Those cards read pinned repositories from your profile. To make them match the section:

1. Open https://github.com/Sagar-1710.
2. Click the **Customize your pins** link near the top of the pinned repositories row.
3. Select the repositories that match this section:
   - `Graph-Mentor`
   - `CipherBox`
   - `ScreenBridge`
   - `HaziriBook`
   - `Astronomy-Hackathon`
4. Save.

If a repository does not exist yet, create it and push at least one commit before pinning it. Pinned-repo cards need a real repository to render.

---

## 9. About the 3D contribution graph workflow

The file `3d-contribution-graph.yml` uses the `gh-3d-contribution-graph` Node package. It:

- Installs Node.js 20.
- Installs the generator globally.
- Runs `gh-3d-contribution-graph generate` with username `Sagar-1710`.
- Writes `3d-contribution-graph.svg`.
- Pushes it to branch `3d-contribution-graph`.

If the GitHub API is rate-limited during a run, the tool may output a fallback image. That is normal. The image still renders in the README.

---

## 10. About the snake workflow

The file `snake.yml` uses `Platane/snake-game-action@v1`. It:

- Runs daily at midnight UTC, and on manual trigger.
- Generates `snake.svg` on branch `&root%2Fsnake`.
- The README `<picture>` tag points to `https://snake-users.vercel.app/api/?username=Sagar-1710&theme=...`. That service reads your public contribution graph and draws the snake. If you want the snake to use the repo's own `snake.svg`, change the `<img>` src in `README.md` to:
  ```
  https://raw.githubusercontent.com/Sagar-1710/&root%2Fsnake/main/snake.svg
  ```
  then re-commit the README.

---

## 11. About the contribution graph workflow

The file `contribution-graph.yml` downloads the activity graph from `github-readme-activity-graph.vercel.app` and stores it in branch `activity-graph`. This is optional: the README also reads the image directly from that service. Keeping a copy in the repo helps if the service is temporarily unreachable.

---

## 12. Verify the result

After setup, open https://github.com/Sagar-1710 and check:

- A waving gradient header with your name.
- A typing SVG that cycles through the about-you lines.
- A 3D contribution graph.
- A snake animation inside a collapsible details block.
- Streak stats, GitHub stats, top languages, activity graph, trophies, fluttpix glances, skill icons.
- A terminal-style block.
- Five pinned project cards.
- Animated social badges.
- A fun quote banner.
- A waving footer.

If anything is missing, open the README in edit mode and check the image URLs. A broken image usually means the URL changed or the workflow has not run yet.

---

## 13. Recommended updates

- Run all three workflows manually once a week if GitHub Actions is paused.
- Refresh the trophies image by re-opening the README and saving it; the `github-profile-trophy` image reloads on README view.
- Add real project repositories and pin them so the project cards show live stats.
- Replace the placeholder social links with your real ones before sharing the profile publicly.

---

## 14. Troubleshooting

**Issue:** Profile README does not appear.
- Fix: Make the repository public. Rename it to exactly `Sagar-1710`. Commit a file named `README.md` in the root.

**Issue:** An image is blank.
- Fix: Wait for the workflow run to finish. Open the image URL directly in a browser to test it. If it fails, open the workflow run log and read the error.

**Issue:** Snake image does not show.
- Fix: The snake service reads the public contribution graph. Commit something to the repo so the graph is not empty, then wait 24 hours or trigger the workflow manually.

**Issue:** 3D graph falls back to a placeholder.
- Fix: This happens when the GitHub API rate limit hits. Wait and re-run the workflow manually.

**Issue:** Social badges lead to wrong pages.
- Fix: Edit `README.md` and replace the placeholder URLs with your real ones.

---

## 15. Files in this setup

| File | Path | Purpose |
| --- | --- | --- |
| README.md | `README.md` | The profile README with all sections |
| SETUP.md | `SETUP.md` | This setup guide |
| Snake workflow | `.github/workflows/snake.yml` | Generates the snake animation |
| 3D graph workflow | `.github/workflows/3d-contribution-graph.yml` | Generates the 3D contribution graph |
| Contribution graph workflow | `.github/workflows/contribution-graph.yml` | Stores a local copy of the activity graph |

---

That is the complete setup. Commit the files, run the workflows once, pin the projects, fix the social links, and the profile is live.
