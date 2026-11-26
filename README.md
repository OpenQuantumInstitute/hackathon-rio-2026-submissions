# Rio Hackathon 2026 — Submissions

This repository collects the final submissions of all teams.

## How to submit

1. **Fork** this repository (button at the top right of this page).
2. In your fork, **copy** the folder `submissions/_template/` to `submissions/<team-name>/`.
   - Use lowercase letters, digits and hyphens only, e.g. `submissions/team-name/`.
3. **Add your work** to that folder: code, notebooks, results, and a filled-in `README.md`.
4. **Commit and push** to your fork.
5. **Open a Pull Request** from your fork to this repository's `main` branch and fill in the checklist.

You can keep pushing to your fork after opening the PR: the PR updates automatically.

### Command-line version

```bash
gh repo fork <OWNER>/<REPO> --clone
cd <REPO>
cp -r submissions/_template submissions/<team-name>
# ... add your files ...
git add submissions/<team-name>
git commit -m "Submission: <team-name>"
git push
gh pr create --fill
```

## Rules

- **Touch only your own folder.** PRs that change files outside `submissions/<team-name>/` will not be merged.
- **One folder per team.**
- **Beware of large files.** GitHub rejects files over 100 MB.
- **The repository is public.** Do not commit API keys, tokens or passwords.

## Questions

Ask your mentor, or open an Issue in this repository.
