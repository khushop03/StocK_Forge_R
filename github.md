# GitHub & Branching Workflow

**Repository:** `https://github.com/khushop03/StocK_Forge_R.git`

This repository uses a **3-tier branching structure** for a 2-person team (**Khush** & **Rajvi**), keeping `main` strictly for verified, production-ready code.

---

## 1. Branch Structure

```text
main                            ← Production-ready, verified code only (protected)
 └── dev                        ← Shared testing/staging branch
      ├── khush/feature/<task>  ← Short-lived per-feature branch
      ├── khush/fix/<task>      ← Short-lived per-fix branch
      ├── rajvi/feature/<task>  ← Short-lived per-feature branch
      └── rajvi/fix/<task>      ← Short-lived per-fix branch
```

### Branch Rules
1. **Never push directly to `main` or `dev`** — always use Pull Requests (PRs).
2. **Always branch off `dev`** when starting a new feature or fix.
3. **Keep task branches short-lived** — merge into `dev` via PR, then delete the task branch.
4. **Promote `dev` → `main`** only when `dev` is tested, verified, and ready for production.

---

## 2. One-Time GitHub Setup

1. Ensure `workflow` scope is enabled (required for `.github/workflows/ci.yml`):
   ```powershell
   gh auth refresh -s workflow
   ```
2. On GitHub (**Settings → Branches**):
   - Set **`main`** as the default branch.
   - Add **Branch Protection Rules** for `main` (and optionally `dev`):
     - Require a Pull Request before merging.
     - Require at least **1 approval** before merging.
     - Require status checks/CI to pass (if configured).

---

## 3. Daily Workflow (Features & Fixes)

### Step 1: Sync `dev` and create your task branch

**For Khush:**
```powershell
git checkout dev
git pull origin dev
git checkout -b khush/feature/<task-name>   # or khush/fix/<bug-name>
```

**For Rajvi:**
```powershell
git checkout dev
git pull origin dev
git checkout -b rajvi/feature/<task-name>   # or rajvi/fix/<bug-name>
```

### Step 2: Work and commit
```bash
git add .
git commit -m "feat: short description of your change"
```
*(Use `fix: ...` for bug fixes.)*

### Step 3: Push your branch
```bash
git push -u origin khush/feature/your-task-name
```

### Step 4: Open a Pull Request into `dev`
1. Go to GitHub and open a PR: **`khush/feature/your-task-name` → `dev`**.
2. Request review from your teammate.
3. Once approved and checks pass, **Merge** the PR and **Delete** the branch on GitHub.

### Step 5: Clean up locally
```bash
git checkout dev
git pull origin dev
git branch -d khush/feature/your-task-name
```

---

## 4. Release Workflow (`dev` → `main`)

When `dev` is tested and ready for production:

1. Open a Pull Request on GitHub: **`dev` → `main`**.
2. Verify all tests/checks pass and get teammate approval.
3. **Merge** into `main` (do **not** delete `dev`).
4. Optionally tag the release:
   ```bash
   git checkout main
   git pull origin main
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```
