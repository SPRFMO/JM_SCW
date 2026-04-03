# Setting Up the GitHub Repository

This guide walks you through setting up the new `github.com/SPRFMO/JM_SCW` repository.

## Step 1: Create the Repository on GitHub

1. Go to [github.com/SPRFMO](https://github.com/SPRFMO)
2. Click **New** (or go to https://github.com/new)
3. Fill in:
   - **Repository name:** `JM_SCW`
   - **Description:** "SPRFMO Jack Mackerel Working Group - Documentation and Workshop Materials"
   - **Visibility:** Public
   - **Initialize with:** None (leave blank - you'll push existing files)
4. Click **Create repository**

## Step 2: Push Local Files to GitHub

You should have a complete local folder structure at:
```
~/Downloads/SPRFMO/JMWG/JM_SCW/
```
(or wherever you save it)

### Option A: Using Git Command Line

```bash
cd ~/Downloads/SPRFMO/JMWG/JM_SCW

# Initialize git (if not already done)
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: JM Working Group organization structure"

# Add remote (replace USERNAME with actual SPRFMO GitHub username)
git remote add origin https://github.com/SPRFMO/JM_SCW.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Option B: Using GitHub Desktop

1. Open GitHub Desktop
2. File → Clone Repository
3. Select the new `SPRFMO/JM_SCW` repository
4. Choose local path (e.g., `~/Documents/SPRFMO/JM_SCW`)
5. Drag your local `JM_SCW` folder contents into the cloned repo
6. Commit and push

## Step 3: Verify Repository Structure

Visit `github.com/SPRFMO/JM_SCW` and verify you see:

```
├── Benchmark_2026/
├── MSE_2026/
├── WorkingGroup_General/
├── Dashboard/
├── README.md
├── WORKFLOW_README.md
├── GITHUB_STRUCTURE.md
├── SETUP_GITHUB.md
└── .gitignore
```

## Step 4: Configure Repository Settings

On GitHub, go to **Settings**:

1. **General**
   - Uncheck "Allow merge commits" (optional - keeps history clean)
   - Uncheck "Allow rebase merging"

2. **Branches**
   - Set `main` as default branch (should be default)

3. **Collaborators** (if needed)
   - Add team members who should have access
   - Invite `SPRFMO/jm-working-group` team if it exists

## Step 5: Create Branch Protection (Optional but Recommended)

Under **Settings → Branches**:

1. Click **Add rule**
2. Branch pattern name: `main`
3. Check:
   - ✓ Require a pull request before merging
   - ✓ Dismiss stale pull request approvals when new commits are pushed
4. Save

This prevents accidental direct pushes to `main`.

## Step 6: Sync Your Local Workspace

After the GitHub repo is live, you can sync with it regularly:

```bash
cd ~/Downloads/SPRFMO/JMWG/JM_Prep_Benchmark_MSE

# When you're ready to submit a paper draft to GitHub:
# 1. Copy finalized file to your local JM_SCW repo
# 2. Commit and push:

cd ~/Documents/SPRFMO/JM_SCW  # or wherever your cloned repo is
git add Benchmark_2026/Papers/BM-01_BaseModel_Author_2026-04-15_v1.qmd
git commit -m "Add BM-01 draft v1 by Author"
git push
```

## Ongoing Use

Once the repo is live:

1. **Authors** submit papers to you (chair)
2. **You** (chair) add them to the appropriate folder and push to GitHub
3. **Working group** can see papers, agendas, reports on GitHub
4. **Dashboard** tracks submission status (update manually or script it)

---

## Troubleshooting

**"fatal: not a git repository"**
```bash
git init
```

**"fatal: refusing to merge unrelated histories"**
```bash
git pull origin main --allow-unrelated-histories
```

**"Permission denied (publickey)"**
- Ensure SSH keys are set up: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- Or use HTTPS with personal access token instead

---

For complete usage instructions, see [WORKFLOW_README.md](WORKFLOW_README.md)
