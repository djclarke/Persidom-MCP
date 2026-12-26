# Steps 0e and 0f. Carry on later, or take an answer back

**e. Carrying on later.** When the user comes back to a definition, find out where it stopped before you ask anything:

1. In a repository, run the same `repo start` again (with the same `--branch`, if one was given). It lists the committed steps and what is not committed. Read the answers behind the steps with `git log -- <path>`, and an uncommitted change with `git diff`. In a plain folder, read `persidom.yaml` and `model/`.
2. Run `--validate` and `--test`.
3. Tell the user in a few lines what is settled and what is still open, going by the steps of this skill. A plain folder doesn't record the answers: an `external` entity may be a decision or only the default, so call it a default instead of asking. In a commit of the short path, `Left at default, not asked` lists what is still open. For an uncommitted change, say what it does and ask whether to keep it (`repo commit`) or take it back. Never discard it unasked. Then do what the user came back for, or recommend the first open step, and don't ask again what a commit already answers.

**f. Taking an answer back.** When the user changes their mind about the last step, say what will go, and then:

- **Not committed, or in a plain folder:** `edit undo` takes back the last `edit`, and run again, the one before it. It covers `edit` only: put back yourself what you wrote by hand for that step (a write file, its lines in `persidom.yaml`), and delete the test of a tool that is gone.
- **Committed:** `repo undo --definition <dir> --body "Asked: ...\nAnswer: ..."` takes back the whole last step, tests and write files included, in a new commit that says why. Run again, it takes back the step before. Never use `git reset` or rewrite the history instead.

Both check the definition first and change nothing if it would no longer work. To change an older answer, make a new `edit` instead of undoing everything after it.
