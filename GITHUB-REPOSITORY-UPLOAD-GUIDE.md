# GitHub Repository Upload Guide

This guide explains how to add learning notes and retained evidence to this archive without losing source context or publishing sensitive information.

## 1. Choose the right location

- `evidence/tryhackme/`: original platform screenshots and dated evidence snapshots.
- `room-records/`: retrospective notes based only on evidence that is actually retained.
- `writeups/`: independent educational notes with references.
- `social-sources/`: carefully curated topic indexes, not raw social-media exports.
- `templates/`: reusable documentation templates.

Keep original evidence separate from later explanations. A screenshot of a completed room is not a substitute for a task-by-task walkthrough.

## 2. Prepare files before uploading

1. Use a descriptive filename. Add a date when it helps establish when the evidence was captured.
2. Preserve the original capture date and source in the accompanying Markdown record.
3. Remove browser tabs, email addresses, phone numbers, account identifiers, QR codes, tokens, cookies, and unrelated personal information when they are not essential.
4. Check image metadata and crop/redact information that should not be public.
5. Do not add a result, command, flag, score, or completion claim unless retained evidence supports it.

Never upload passwords, API keys, session cookies, private correspondence, raw account exports, private target data, or another person's credentials.

## 3. Upload with Git (Windows PowerShell, macOS, or Linux)

Clone the repository once:

```bash
git clone https://github.com/Cyb3rVigil/cybersecurity-learning-archive.git
cd cybersecurity-learning-archive
```

Create a small branch for the change:

```bash
git switch -c docs/add-learning-record
```

Copy the prepared files into the correct folder, then inspect the change:

```bash
git status --short
git diff --stat
git add evidence/tryhackme/ room-records/
git diff --cached --check
git diff --cached --name-only
```

Stage only the paths you intend to publish. Do not use `git add .` when unrelated downloads or private files may be present.

Commit and push:

```bash
git commit -m "docs: add dated learning evidence"
git push -u origin docs/add-learning-record
```

Open a pull request on GitHub, review the rendered Markdown and images, then merge it when the paths and content are correct. For a personal repository, you may also commit directly to `main`, but a branch makes review and rollback easier.

## 4. Upload through the GitHub website

1. Open the repository and navigate to the destination folder.
2. Select **Add file → Upload files**.
3. Select only the sanitized files and add a commit message that describes the change.
4. Commit to a new branch and open a pull request when practical.
5. Open each uploaded image and Markdown file after the commit to confirm it renders as expected.

## 5. Final review checklist

- [ ] The file is in the correct folder and has a descriptive name.
- [ ] The date, source, and evidence limitations are clear.
- [ ] The content distinguishes direct observations from assumptions.
- [ ] No secrets, personal identifiers, private target data, or third-party personal information are exposed.
- [ ] Markdown links and image paths point to files that exist.
- [ ] The record does not claim a certification, completed lab, or vulnerability finding beyond the retained evidence.

## 6. Updating or removing a record

Prefer a follow-up commit that explains the correction. When removing public sensitive data, also consider whether it remains in Git history, forks, cached copies, or downloaded artifacts; deleting the current file alone does not erase historical copies. Rotate any credential that was exposed.

## Publishing principle

Keep the archive auditable: preserve source evidence, label retrospective notes honestly, cite public technical references, and publish only material you are authorised to share.
