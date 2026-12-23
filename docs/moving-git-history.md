# Moving Git Commit History into This Monorepo

This guide explains how to import an existing standalone Git repository into `apps/<app-name>` while preserving its full commit history (authors, timestamps, commit messages, and merge commits) and keeping all paths cleanly scoped under `apps/<app-name>/`.

## Why Rewrite Paths Instead of Plain `git subtree add`?

Rewriting each commit's paths to `apps/<app-name>/...` in a temporary clone before merging into the monorepo has several advantages:

- `git log -- apps/<app-name>` shows the full commit history of the app (not just a single merge commit).
- GitHub directory history, IDE `git blame`, and `moon` VCS change detection all track the full history under `apps/<app-name>/`.
- Using `git filter-branch --index-filter` operates purely on Git's index (never checking out files to disk), which safely handles filenames with spaces and case-variant paths on macOS.

---

## Prerequisites

- Git 2.38+ (for `git merge-tree --write-tree --allow-unrelated-histories`)
- Python 3 (used in the index-filter step to safely handle spaces and quoted filenames)
- The standalone repository already cloned at `apps/<app-name>` (or anywhere locally)

Set shell variables for the app you are importing:

```bash
MONOREPO="/Users/sysadm/repos/bootcamp-projects-monorepo"
APP_NAME="my_app"
APP_PREFIX="apps/${APP_NAME}"
SOURCE_REPO="${MONOREPO}/${APP_PREFIX}"
TMP_CLONE="/tmp/${APP_NAME}_migrate"
BRANCH="main"
```

---

## Step 1: Inspect the Source Repository

Check the branch name, commit count, and any uncommitted local files in the source repo before starting:

```bash
git -C "$SOURCE_REPO" status
git -C "$SOURCE_REPO" show-ref
git -C "$SOURCE_REPO" rev-list --count "$BRANCH"
```

Record the original commit count and root tree hash for verification later:

```bash
ORIG_COUNT=$(git -C "$SOURCE_REPO" rev-list --count "$BRANCH")
ORIG_TREE=$(git -C "$SOURCE_REPO" rev-parse "${BRANCH}^{tree}")
echo "Original commits: $ORIG_COUNT | Original tree: $ORIG_TREE"
```

---

## Step 2: Clone to a Temporary Directory and Rewrite Paths

Clone using `--no-hardlinks` so the temporary copy is completely independent of the original repository, then rewrite every commit so all files live under `apps/<app-name>/`:

```bash
rm -rf "$TMP_CLONE"
git clone --no-hardlinks "$SOURCE_REPO" "$TMP_CLONE"

APP_PREFIX="$APP_PREFIX" FILTER_BRANCH_SQUELCH_WARNING=1 \
git -C "$TMP_CLONE" filter-branch --index-filter 'python3 -c "
import os, subprocess, sys
prefix = os.environ[\"APP_PREFIX\"].encode() + b\"/\"
out = subprocess.check_output([\"git\", \"ls-files\", \"-s\"])
if not out:
    sys.exit(0)
lines = []
for line in out.splitlines(True):
    meta, path = line.split(b\"\t\", 1)
    if path.startswith(b\"\\\"\"):
        new_path = b\"\\\"\" + prefix + path[1:]
    else:
        new_path = prefix + path
    lines.append(meta + b\"\t\" + new_path)
subprocess.run([\"git\", \"read-tree\", \"--empty\"], check=True)
subprocess.run([\"git\", \"update-index\", \"--index-info\"], input=b\"\".join(lines), check=True)
"' --prune-empty --tag-name-filter cat -- "$BRANCH"
```

---

## Step 3: Verify Commit Count and Tree Parity

Confirm that the rewritten branch has the exact same commit count and a byte-for-byte identical Git tree under `apps/<app-name>`:

```bash
NEW_COUNT=$(git -C "$TMP_CLONE" rev-list --count "$BRANCH")
NEW_TREE=$(git -C "$TMP_CLONE" rev-parse "${BRANCH}:${APP_PREFIX}")

echo "Original: count=$ORIG_COUNT tree=$ORIG_TREE"
echo "Rewritten: count=$NEW_COUNT tree=$NEW_TREE"
```

Both `count` and `tree` **must match exactly** before proceeding. You can also spot-check the rewritten log:

```bash
git -C "$TMP_CLONE" log --stat -n 3 "$BRANCH"
```

---

## Step 4: Import History into the Monorepo

Fetch the rewritten branch into the monorepo's `FETCH_HEAD`:

```bash
git -C "$MONOREPO" fetch "$TMP_CLONE" "$BRANCH"
```

Then choose **Option A** (if the monorepo already has commits — the normal case) or **Option B** (if the monorepo has no commits yet).

### Option A: Append to an Existing Monorepo (Recommended)

This uses Git plumbing (`merge-tree` + `commit-tree` + `update-ref` + `read-tree`) to merge the unrelated history cleanly **without touching or overwriting any uncommitted working-tree files** (such as `moon.yml`, `node_modules/`, or `.env`):

```bash
# 1. Build the merged tree in memory (combining current HEAD and FETCH_HEAD)
MERGED_TREE=$(git -C "$MONOREPO" merge-tree --write-tree --allow-unrelated-histories HEAD FETCH_HEAD)

# 2. Create a standard two-parent merge commit
MERGE_COMMIT=$(git -C "$MONOREPO" commit-tree "$MERGED_TREE" \
  -p HEAD \
  -p FETCH_HEAD \
  -m "Merge ${APP_NAME} history into ${APP_PREFIX}")

# 3. Advance the current branch and sync the index without modifying disk files
git -C "$MONOREPO" update-ref refs/heads/main "$MERGE_COMMIT"
git -C "$MONOREPO" read-tree HEAD
```

> **Alternative:** If `apps/<app-name>` does **not** yet exist on disk inside the monorepo and your working tree is clean, you can run a standard merge instead:
>
> ```bash
> git -C "$MONOREPO" merge --allow-unrelated-histories FETCH_HEAD -m "Merge ${APP_NAME} history into ${APP_PREFIX}"
> ```

### Option B: Import the Very First Project into an Empty Monorepo

If the monorepo has no commits yet (`No commits yet`):

```bash
git -C "$MONOREPO" update-ref refs/heads/main FETCH_HEAD
git -C "$MONOREPO" read-tree HEAD
```

---

## Step 5: Verify in the Monorepo

Verify that the monorepo's `HEAD` contains the exact tree hash for the imported app and that its commit log is intact:

```bash
git -C "$MONOREPO" rev-parse "HEAD:${APP_PREFIX}"   # Must match ORIG_TREE
git -C "$MONOREPO" rev-list --count HEAD
git -C "$MONOREPO" log --oneline -n 10 -- "$APP_PREFIX"
```

---

## Step 6: Remove the Nested `.git` Directory and Temp Clone

Once Step 5 is verified, all commit objects live inside the root monorepo's `.git` directory. You can safely delete the nested `.git` folder inside `apps/<app-name>` (and the temporary clone) without losing any commit history:

```bash
rm -rf "${SOURCE_REPO}/.git" "$TMP_CLONE"
```

Verify the final working tree status:

```bash
git -C "$MONOREPO" status
```

Only any uncommitted local files (for example `apps/<app-name>/moon.yml`, updated lockfiles, etc.) should appear as modified or untracked.

---

## Step 7: Register the App in Moon and Commit Remaining Files

1. Add the project to `.moon/workspace.yml`:
   ```yaml
   projects:
     recipe_be: 'apps/recipe_be'
     recipe_fe: 'apps/recipe_fe'
     my_app: 'apps/my_app'
   ```
2. Create `apps/<app-name>/moon.yml` based on `apps/<app-name>/package.json`.
3. Commit the workspace and project configuration changes in logical commits:
   ```bash
   git -C "$MONOREPO" add .moon/workspace.yml "apps/${APP_NAME}/moon.yml"
   git -C "$MONOREPO" commit -m "chore(${APP_NAME}): register project and add moon configuration"
   ```
