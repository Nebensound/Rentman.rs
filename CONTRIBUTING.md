# Contributing

Thanks for helping improve `rentman-client`.

## Before you start

- For bugs and feature requests, open an issue with the matching form first.
- Security problems are reported privately, see [SECURITY.md](SECURITY.md).
- Larger architecture changes start with a short concept and task list in the
  issue.

## Rules

Every change is reviewed against [`AGENTS.md`](AGENTS.md): the organization's
coding guidelines and the rules this repository adds to them. The README is
the technical documentation; a change to how the crate behaves or is built
updates it in the same pull request.

## Local checks

The organization's central pipeline checks every pull request, and
`nebensound / Check` has to pass. The README section "Checks" lists what it
runs and how to run the same locally with `nebensound-repo`. Live API tests are
optional and need a token; see the same section.

## Pull requests and releases

- Keep pull requests small and focused; describe problem, solution, and test
  evidence (the pull request template asks for them).
- The title is a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/),
  since the squash merge takes it as its message. It decides the version: a
  breaking change (`!` after the type) raises the minor version while the
  crate is below `1.0.0`, everything else the patch version.
- Every merge into `main` publishes a release to crates.io, also a merge that
  changes only documentation. Changes meant to become one version go into one
  pull request. The README section "Releasing" has the details.
