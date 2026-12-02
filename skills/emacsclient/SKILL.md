---
name: emacsclient
description: 'Always use emacsclient instead of emacs. This applies to all Emacs operations: user requests, byte compilation, check-parens, running ERT tests, and any other elisp evaluation. Exception: a project''s own test/build entry points (make test, eask, eldev, CI scripts) may run even though they spawn emacs --batch internally.'
tools: Bash
---

# Always use emacsclient

The user has an Emacs server running. **All** Emacs operations must go through `emacsclient`, never `emacs` or `emacs --batch`. This includes both user-requested actions and agent-initiated operations like byte compilation, syntax checking, or running tests.

The one exception is a project's own test/build entry point (see Rules).

## Examples

- Open a file: `emacsclient --no-wait "/path/to/file"`
- Evaluate elisp: `emacsclient --eval '(some-function)'`
- Open at a line: `emacsclient --no-wait +42 "/path/to/file"`
- Byte compile a file:
  ```sh
  emacsclient --eval '
  (byte-compile-file "/path/to/file.el")'
  ```
- Check parentheses:
  ```sh
  emacsclient --eval '
  (with-temp-buffer
    (insert-file-contents "/path/to/file.el")
    (check-parens))'
  ```
- Run targeted ERT tests (never `ert-run-tests-batch-and-exit` here: it would kill the user's Emacs):
  ```sh
  emacsclient --eval '
  (progn
    (load "/path/to/test-file.el" nil t)
    (ert-run-tests-batch "pattern"))'
  ```
- Run a project's full test suite: `make test` (or the project's equivalent).

## Rules

- Always use `emacsclient`, never call `emacs` or `emacs --batch` directly.
- Exception: a project's own test/build entry points (e.g. `make test`, `eask test`,
  `eldev test`, CI scripts) may be run even though they spawn `emacs --batch`
  internally. Prefer them for full test suites: they run in a clean, isolated Emacs
  and can't wedge the user's session.
- Use emacsclient for targeted checks (single tests, byte-compile, checkdoc,
  evaluating code against the live session).
- Use `--no-wait` when opening files so the command returns immediately.
- Use `--eval` when evaluating elisp.
- Always format `--eval` elisp across multiple lines with proper indentation.
- Run `emacsclient` commands via the Bash tool.
