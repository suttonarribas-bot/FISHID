# Git Setup and GitHub Pages Instructions

## Git Commands

Since the repository is already initialized and the remote is configured, run these commands:

### 1. Add all files
```bash
git add .
```

### 2. Create initial commit
```bash
git commit -m "Initial FishID site"
```

### 3. Rename branch to main (if needed)
```bash
git branch -M main
```

### 4. Push to GitHub
```bash
git push -u origin main
```

**Note:** If you haven't set up authentication yet, GitHub may prompt you for credentials. You can use:
- Personal Access Token (recommended)
- GitHub CLI (`gh auth login`)
- SSH keys

## Complete Command Sequence

Here's the full sequence in one block:

```bash
git add .
git commit -m "Initial FishID site"
git branch -M main
git push -u origin main
```

## GitHub Pages Configuration

After pushing your code, set up GitHub Pages:

### Steps in GitHub Web UI:

1. **Go to your repository:** https://github.com/suttonarribas-bot/FISHID

2. **Navigate to Settings:**
   - Click the "Settings" tab at the top of your repository

3. **Go to Pages section:**
   - In the left sidebar, click "Pages" (under "Code and automation")

4. **Configure source:**
   - **Source:** Select "Deploy from a branch"
   - **Branch:** Select `main` from the dropdown
   - **Folder:** Select `/ (root)` from the dropdown
   - Click "Save"

5. **Wait for deployment:**
   - GitHub will build and deploy your site (usually takes 1-2 minutes)
   - You'll see a green checkmark when it's ready

### Your Site URL

Once deployed, your site will be available at:

**https://suttonarribas-bot.github.io/FISHID/**

Or if your username is different, replace `suttonarribas-bot` with your actual GitHub username.

### Note on GitHub Pages

GitHub Pages will automatically:
- Serve your Markdown files (index.md, approach.md, results.md)
- Apply Jekyll processing (if enabled)
- Make your CSS and images available

If you need to customize the layout further, you can:
- Add a `_config.yml` file for Jekyll configuration
- Create a `_layouts/default.html` template
- Or use GitHub's automatic Jekyll rendering (which should work with your current setup)

## Troubleshooting

- **If push fails:** Make sure you have write access to the repository
- **If Pages doesn't work:** Check that all files are in the `main` branch and the branch is set as the source
- **If CSS doesn't load:** Verify the paths in your markdown files match the actual file structure

