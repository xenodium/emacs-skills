---
name: succinct-commit-message
description: 'This skill should be used when the user invokes "/succinct-commit-message" to draft a succinct commit message for the current changes, following the repository''s existing commit style.'
tools: Bash
disable-model-invocation: true
---

# Draft a commit message

Draft a succinct commit message for the current changes that matches the style of the repository's existing commits.

## Steps

1. Determine the changes to describe:
   - If anything is staged (`git diff --cached --stat`), describe only the staged changes (`git diff --cached`).
   - Otherwise, describe all local changes (`git diff HEAD` plus untracked files from `git status --porcelain`).
   - If there are no changes, inform the user and stop.
2. Learn the existing style from recent history: `git log --format='%B---' -30` (raw messages, so blank lines between subject and body are preserved). Note:
   - Subject length, capitalisation and trailing punctuation.
   - Mood and tense (e.g. "Adds /foo", "Adding foo", "Fix foo").
   - Prefixes or conventions (e.g. `feat:`, component names, issue references like `#123`).
   - Whether bodies are used, and how long they typically are.
3. Draft the message.

## Rules

- Match the existing style above any generic convention, except for the blank line rule below.
- Keep it succinct: a single subject line unless the repository regularly uses bodies and the change genuinely needs one.
- Describe how things work now, not how they used to. State the new behaviour (e.g. "Reuse the foreground color for /gnuplot plots"), not the old one or the transition from it (e.g. avoid "Previously X, now Y" or "No longer does X").
- When including a body, always separate it from the subject line with exactly one blank line, even if the history doesn't appear to.
- Add why only if it's not obvious. Don't list files or restate the diff.
- Don't add trailers (e.g. `Co-Authored-By`) unless the existing history uses them.
- Output only the commit message in a code block, with no preamble or explanation.
- Don't commit, stage or modify anything.
