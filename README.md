<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./light.svg">
    <img src="./dark.svg" alt="Sayyed Kashaf Zulfikar Ali — BSc Data Science Student, Aspiring Data Scientist">
  </picture>
</div>

<br/>

### About

Hi, I'm **Sayyed Kashaf Zulfikar Ali** — a **2nd Year BSc Data Science student** based in **Mumbai** and an **Aspiring Data Scientist**.

- **Education:** 2nd Year BSc Data Science Student
- **Focus:** Data Science
- **Location:** Mumbai
- **Experience:** None

---
# 🐍 GitHub Contribution Snake
## Complete Setup Guide for GitHub Profile README

Add an animated Snake that eats your GitHub contribution graph directly to your GitHub Profile README.

This setup:
- 🐍 Generates an animated contribution Snake
- 🌙 Supports GitHub Dark Mode
- ☀️ Supports GitHub Light Mode
- 🔄 Automatically updates every day
- ⚡ Uses SVG-only generation
- 📦 Stores generated files in a separate output branch

GitHub username used in this guide: **sayyedkashaf**

---

## 1. What You'll Build

Your GitHub profile will contain a section called "📊 GitHub Contributions" showing an animated Snake that moves across your contribution graph and eats the squares. The Snake is generated from your own GitHub contribution graph.

---

## 2. Requirements

- A GitHub account
- A GitHub Profile README (the repo `sayyedkashaf/sayyedkashaf`, already created)
- Permission to create a repository
- GitHub Actions enabled

No external server is required.

---

## 3. GitHub Username

Username: `sayyedkashaf`

Profile URL: https://github.com/sayyedkashaf

---

## 4. Create the Snake Repository

Create a new GitHub repository at https://github.com/new

Repository name: `github-snake`

Settings:
- Public: ✅
- Add README: ❌
- .gitignore: ❌
- License: ❌

Click **Create repository**.

Your repository should be: `sayyedkashaf/github-snake`

This must be a separate repository from your profile repository.

---

## 5. Create the GitHub Actions Workflow

Open the new `github-snake` repository.

Select **Add file → Create new file** and create this file:

```
.github/workflows/snake.yml
```

GitHub will automatically create the required folders.

---

## 6. Add the Workflow

Paste the following code:

```yaml
name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"

  workflow_dispatch:

  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write

    runs-on: ubuntu-latest
    timeout-minutes: 5

    steps:
      - name: Generate GitHub Contribution Snake
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: sayyedkashaf
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Publish Snake
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

The username must stay exactly `sayyedkashaf`, with no `https://github.com/` and no `@`.

---

## 7. Commit the Workflow

Scroll to the bottom and click **Commit changes**.

You should now have:

```
github-snake
└── .github
    └── workflows
        └── snake.yml
```

---

## 8. Configure GitHub Actions Permissions

Go to: `github-snake → Settings → Actions → General`

Find **Workflow permissions**, select **Read and write permissions**, then click **Save**.

This allows the workflow to publish the generated SVG files to the output branch.

---

## 9. Run the Workflow

Go to `github-snake → Actions`, click **Generate Contribution Snake**, then select **Run workflow** and click **Run workflow** again.

Wait for it to finish. You should see these successful steps:

```
✓ Generate GitHub Contribution Snake
✓ Publish Snake
```

---

## 10. Check the Output Branch

Return to the **Code** tab and open the branch selector. You should now have two branches:

```
main
output
```

Select `output`. You should see:

```
github-snake.svg
github-snake-dark.svg
```

---

## 11. Test the Generated SVG

Light version:

```
https://raw.githubusercontent.com/sayyedkashaf/github-snake/output/github-snake.svg
```

Dark version:

```
https://raw.githubusercontent.com/sayyedkashaf/github-snake/output/github-snake-dark.svg
```

Open each URL in your browser. If the SVG appears, the generation is working.

---

## 12. Open Your GitHub Profile README

Your profile README repository is:

```
https://github.com/sayyedkashaf/sayyedkashaf
```

Edit `README.md`.

IMPORTANT: Do NOT replace or delete the existing content (banner, About section, etc.). Only ADD the Snake section below the existing content. Run `git pull` first if editing locally.

---

## 13. Add the Snake to Your README

Add this section wherever you want the Snake to appear:

```html
<h2 align="center">📊 GitHub Contributions</h2>

<p align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/sayyedkashaf/github-snake/output/github-snake-dark.svg"
    />

    <source
      media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/sayyedkashaf/github-snake/output/github-snake.svg"
    />

    <img
      src="https://raw.githubusercontent.com/sayyedkashaf/github-snake/output/github-snake.svg"
      alt="GitHub Contribution Snake"
      width="100%"
    />
  </picture>
</p>
```

---

## 14. Recommended Placement

Place the Snake after your GitHub statistics section and before your social links:

```markdown
## 📊 GitHub Stats

<!-- GitHub stats -->

---

(Snake section from step 13)

---

## 📫 Connect With Me

<!-- Social links -->
```

---

## 15. How Dark and Light Mode Work

The README uses `<picture>` with two different SVG files.

- Light Mode: GitHub loads `github-snake.svg`
- Dark Mode: GitHub loads `github-snake-dark.svg`

GitHub chooses automatically based on the viewer's appearance setting. No JavaScript is required.

---

## 16. Automatic Updates

The workflow runs:
- Every day at midnight UTC (`schedule`)
- Whenever you run it manually (`workflow_dispatch`)
- Whenever you push to the main branch (`push`)

Flow:

```
GitHub Contributions → GitHub Actions → Platane/snk → Generate SVG → output branch → Profile README → Animated Snake 🐍
```

---

## 17. Troubleshooting

**Problem: output branch does not appear**
Check `Repository → Settings → Actions → General → Workflow permissions` and make sure **Read and write permissions** is selected. Then run the workflow again.

**Problem: Workflow fails with permission errors**
Make sure the workflow contains `permissions: contents: write` and that repository Actions have Read and write permissions.

**Problem: Snake image doesn't appear**
First open the generated SVG directly:
`https://raw.githubusercontent.com/sayyedkashaf/github-snake/output/github-snake.svg`
If it doesn't open, the workflow or output branch needs fixing. If it opens but doesn't appear in your README, check that the username is spelled `sayyedkashaf` in all three URLs.

**Problem: Dark mode doesn't work**
Make sure the README contains both `<source>` tags (dark and light) and that both files exist: `github-snake.svg` and `github-snake-dark.svg`.

**Problem: Username is incorrect**
Correct: `github_user_name: sayyedkashaf`
Wrong: `github_user_name: https://github.com/sayyedkashaf`
Wrong: `github_user_name: @sayyedkashaf`

---

## 18. Complete File Structure

```
github-snake/            (main branch)
└── .github/
    └── workflows/
        └── snake.yml

github-snake/            (output branch, generated)
├── github-snake.svg
└── github-snake-dark.svg
```

---

## 19. Copy-Paste Checklist

- ☐ Create `github-snake` repository
- ☐ Make repository public
- ☐ Create `.github/workflows/snake.yml`
- ☐ Add the Snake workflow
- ☐ Confirm username is `sayyedkashaf`
- ☐ Commit the workflow
- ☐ Enable Read and write permissions
- ☐ Open Actions
- ☐ Run Generate Contribution Snake
- ☐ Wait for workflow to finish
- ☐ Check output branch
- ☐ Verify `github-snake.svg`
- ☐ Verify `github-snake-dark.svg`
- ☐ Open profile README (`sayyedkashaf/sayyedkashaf`)
- ☐ Add the Snake HTML below existing content
- ☐ Commit README
- ☐ Open GitHub profile
- ☐ Verify Snake animation

- ---

### Connect

- **Portfolio:** [sayyedkashaf.github.io/kashaf-portfolio](https://sayyedkashaf.github.io/kashaf-portfolio/)
- **GitHub:** [github.com/sayyedkashaf](https://github.com/sayyedkashaf/)
- **LinkedIn:** [linkedin.com/in/kashaf-sayyed-712635379](https://www.linkedin.com/in/kashaf-sayyed-712635379)
- **Email:** [kashafsayyed2008@gmail.com](mailto:kashafsayyed2008@gmail.com)
