# Git Push Guide
## How to Push Your Workshop Materials to GitHub

---

## ✅ Changes Ready to Push

All workshop materials have been committed locally and are ready to push to your GitHub repository:

```
✓ presentation/slide-deck-detailed.md (41 slides)
✓ presentation/presenter-notes-detailed.md (complete minute-by-minute guide)
✓ presentation/backup-presentation.md (already existed)
✓ README.md (updated with comprehensive overview)
```

---

## 🚀 Push Instructions

### Step 1: Verify Your Remote

```bash
cd ~/efficient-ai-engineering-demo
git remote -v
```

**Expected output:**
```
origin  https://github.com/msftsean/efficient-ai-engineering-demo.git (fetch)
origin  https://github.com/msftsean/efficient-ai-engineering-demo.git (push)
```

If you see this, skip to Step 3.

---

### Step 2: Add Remote (if needed)

If the remote isn't configured:

```bash
git remote add origin https://github.com/msftsean/efficient-ai-engineering-demo.git
```

---

### Step 3: Push Your Changes

```bash
git push -u origin master
```

**If you're prompted for credentials:**

#### Option A: Use GitHub Personal Access Token
1. Go to GitHub.com → Settings → Developer Settings → Personal Access Tokens
2. Generate new token (classic) with `repo` scope
3. Use token as password when prompted

#### Option B: Use SSH (recommended for future)
```bash
# Check if you have SSH key
ls -la ~/.ssh

# If not, generate one
ssh-keygen -t ed25519 -C "your_email@example.com"

# Add to GitHub
cat ~/.ssh/id_ed25519.pub
# Copy output and add to GitHub.com → Settings → SSH Keys

# Change remote to SSH
git remote set-url origin git@github.com:msftsean/efficient-ai-engineering-demo.git

# Push
git push -u origin master
```

---

### Step 4: Verify on GitHub

1. Go to https://github.com/msftsean/efficient-ai-engineering-demo
2. Verify you see:
   - Updated README.md
   - New files in `presentation/` folder
   - Recent commit message

---

## 📦 What You're Pushing

### Commit Details

**Commit Message:**
```
Add comprehensive presentation materials: detailed slide deck, 
minute-by-minute presenter notes, and updated README

- slide-deck-detailed.md: Complete 41-slide deck with presenter 
  notes for each slide
- presenter-notes-detailed.md: Minute-by-minute timing guide with 
  exact scripts, energy cues, and emergency procedures
- Updated README.md: Comprehensive overview with quick start 
  guide and success metrics
- All materials ready for 90-minute interactive workshop delivery
```

**Files Modified:**
- `README.md` (completely rewritten)
- `PUSH_INSTRUCTIONS.md` (from previous session)

**Files Added:**
- `presentation/slide-deck-detailed.md` (new)
- `presentation/presenter-notes-detailed.md` (new)
- `GIT_PUSH_GUIDE.md` (this file)

---

## 🔍 Verify Your Commit Locally

Before pushing, verify everything is committed:

```bash
git status
```

**Should show:**
```
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

View your commit:
```bash
git log -1 --stat
```

---

## 🚨 Troubleshooting

### Issue: "fatal: Authentication failed"

**Solution:** Use Personal Access Token instead of password
1. Generate token at: https://github.com/settings/tokens
2. Use token as password when prompted

---

### Issue: "Updates were rejected because the remote contains work"

**Solution:** Pull first, then push
```bash
git pull origin master --rebase
git push -u origin master
```

---

### Issue: "Permission denied (publickey)"

**Solution:** Set up SSH key (see Step 3, Option B above)

---

## ✨ After Successful Push

1. **Verify on GitHub**: Check all files appear correctly
2. **Test clone**: Clone repo in new location to verify
3. **Share with team**: Send GitHub URL to colleagues
4. **Continue work**: Make further edits as needed

---

## 📞 Still Having Issues?

If push fails after trying these steps:

1. Check GitHub repository exists and you have write access
2. Verify your internet connection
3. Try GitHub Desktop app as alternative
4. Contact GitHub support if authentication issues persist

---

## 🎯 Quick Reference

**Most common command sequence:**
```bash
# Navigate to repo
cd ~/efficient-ai-engineering-demo

# Check status
git status

# Pull latest (if working with others)
git pull origin master

# Add changes
git add -A

# Commit
git commit -m "Your commit message"

# Push
git push origin master
```

---

**Your changes are ready to go! Just run the push command when you're ready. 🚀**
