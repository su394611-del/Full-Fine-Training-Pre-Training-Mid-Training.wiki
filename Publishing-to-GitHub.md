# Publish the repository and Wiki

**GitHub code repositories and GitHub Wikis are two separate Git repositories.** Publishing the main ZIP's Markdown files to the code repo does **not** automatically populate its Wiki tab.

## A. Publish code

1. Extract the **complete repository ZIP** (flat layout: `scripts/`, `wiki/`, `docs/`, Python source at extraction root).
2. Copy the extracted files into the intended existing Git repository checkout, reviewing filenames and `.gitignore` first.
3. Run `git status`, `git add`, `git commit`, and `git push` in that checkout.
4. Exclude generated checkpoints, datasets with sensitive information, secrets, and model binaries.

If the main repository already contains commits, do not initialize an unrelated history and force-push it; use a normal clone/pull workflow.

## B. Publish Wiki

1. On GitHub, enable **Settings → General → Features → Wikis**.
2. Open the repository's **Wiki** tab and create an initial **Home** page if it doesn't exist.
3. In PowerShell, change into the extracted package folder containing `scripts` and `wiki`.
4. Preview proposed Wiki updates:

```powershell
.\scripts\publish-wiki.cmd -Owner "YOUR_USERNAME" -Repository "YOUR_REPOSITORY" -DryRun
```

5. Publish only after reviewing the changes:

```powershell
.\scripts\publish-wiki.cmd -Owner "YOUR_USERNAME" -Repository "YOUR_REPOSITORY"
```

6. Type `PUBLISH` at the prompt to commit and push the Wiki pages.

The launcher locates the pages relative to the script location, clones `<owner>/<repository>.wiki.git` into a **unique disposable temp folder**, avoids the reserved PowerShell `$HOME` variable, and never force-pushes. Existing Wiki pages with the same names are **replaced** on push; preview them first.

The Wiki-only ZIP is an alternative for manual upload. Extract its **Markdown files directly at the root of the Wiki checkout**; `Home.md` and `_Sidebar.md` must not be nested inside another `wiki/` folder.
