# agent-skills CI tooling

This branch holds the Python checks for the SocialSeal plugin on `main`. They live
here, not on `main`, because the Claude plugin directory refuses scripts from
organisations it hasn't verified, and it scans every file on the submitted branch.

`main`'s `validate-skills` workflow checks this branch out, copies `scripts/` and
`tests/` into the plugin checkout, and runs:

```bash
python -m unittest discover -s tests -p 'test_*.py'
python scripts/validate_public_repo.py
```

To run them locally from a `main` checkout:

```bash
git worktree add ../agent-skills-ci-tooling ci-tooling
cp -R ../agent-skills-ci-tooling/scripts ../agent-skills-ci-tooling/tests .
python -m unittest discover -s tests -p 'test_*.py' && python scripts/validate_public_repo.py
git clean -fdq scripts tests  # remove the copies again; never commit them to main
```

When a change on `main` adds a skill or changes a trigger phrase, update
`trigger_expectations` and the expected skill count in
`scripts/validate_public_repo.py` here first, so `main`'s CI keeps passing.
