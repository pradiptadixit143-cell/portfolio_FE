# Fix "repository not found" and "no upstream configured"

## What’s wrong
- The remote **https://github.com/DIXITPRADIPTA/pk_portfolio** does not exist (or you don’t have access).
- Because of that, branch `main` has no upstream and Git shows "no upstream configured".

## Fix (do this once)

### 1. Create the repo on GitHub
1. Open **https://github.com/new**
2. **Repository name:** `pk_portfolio`
3. Choose **Public** (or Private if you prefer)
4. **Do not** add a README, .gitignore, or license (you already have local code)
5. Click **Create repository**

### 2. Push and set upstream
In a terminal, from your project folder:

```powershell
cd "c:\Users\ASUS\Desktop\pk_portfolio"
git push -u origin main
```

After this, "repository not found" and "no upstream configured" will be resolved.

---

**If you use a different GitHub username or repo name:** update the remote first, then push:

```powershell
git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```
