# Contributing to IncepTools

These are the org-wide defaults. Where a repository has its own `CONTRIBUTING.md`, that
one wins — it has the setup, test and lint commands for that stack.

## Before you write code

For anything beyond a typo or an obvious one-line fix, **open an issue or a discussion
first**. Describe the problem you hit, not the solution you have in mind. We will usually
agree on the shape in a couple of comments, and that is much cheaper than a rewrite after
review.

These projects are opinionated on purpose. A change that adds a second way to do something
we already do needs an argument for why the first way is not enough.

## Working on a change

1. Fork, then branch from `main`. Name it for the work: `fix/outbox-retry-backoff`.
2. Keep the change focused. Unrelated refactors belong in their own pull request —
   they make review slower and bisects harder.
3. **Add a test.** A bug fix should come with a test that fails before it and passes
   after. A new feature should come with tests for the path people will actually take.
4. Update the docs in the same pull request. Undocumented behaviour is unfinished.
5. Run the repository's lint and test commands locally before you push. CI will run them
   anyway; finding it yourself is faster.

## Commits and pull requests

Write commit subjects in the imperative — "Add retry backoff to outbox dispatcher", not
"Added" or "Adds". Explain *why* in the body if the diff does not make it obvious.

In the pull request description, say what changed and how you verified it. Link the issue
with `Closes #123`. If the change is user-visible, say so — it needs a changelog entry.

Expect review comments. They are about the code, not about you; we leave them on each
other's work too. Push follow-up commits rather than force-pushing mid-review, so
reviewers can read what changed.

## Style

Each repository pins its own formatter and linter — `gofmt`/`golangci-lint`, `ruff`,
`rustfmt`/`clippy`, `prettier`/`eslint`. Run them; do not hand-format around them, and do
not reformat files you did not otherwise touch.

## Licensing

By contributing, you agree your contribution is licensed under the repository's license
(Apache-2.0 or MIT unless stated otherwise) and that you have the right to submit it.

## Conduct

Everything here runs under the [Code of Conduct](CODE_OF_CONDUCT.md). Be the kind of
reviewer and contributor you would want to run into on a bad day.
