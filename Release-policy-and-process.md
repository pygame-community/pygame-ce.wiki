While we don't have a super-formal/fully-codified release policy (yet), there are some things that generally have been followed in most of our releases.

## Versioning policy

- Version tags are of the form `X.Y.Z` (eg. `2.3.0`). Historically, semantic versioning wasn't followed exactly, and there are no immediate plans to shift to it either.
- Developmental versions are suffixed with `.dev{x}` (eg. `2.3.1.dev2`). `x` is odd during development leading up to a release, and `x` is even for pre-releases.

## Release process

This is to be executed by the Steering Council, or release manager(s) chosen by the Steering Council.

### Before a release

1. Address all "critical" issues that may block a release.
2. Ask around for changes any contributors want to see in the release.

### Doing the release

1. Make a branch called `release/[versionname]` on the `pygame-ce` GitHub repository, with one version bump commit (see the [`2.5.8` commit](https://github.com/pygame-community/pygame-ce/commit/c8200a9eaa530f884a0a4c3384cefc48006e58be) as an example).
    - [CI](https://github.com/pygame-community/pygame-ce/actions/workflows/release-gh-draft.yml) runs on this branch. Once it passes, all wheels are uploaded onto a release that CI drafts automatically.
    - If CI fails due to a transient (random) error, the CI can be rerun by pushing a new commit or by deleting the GitHub branch and pushing it again.
2. Write the release notes in this draft release. During this time, contributors (who are org members) are free to test out the wheels, help with the notes and give feedback.
A checklist useful for testing:
    - Make sure the unit tests pass locally.
    - Run a couple of examples and games.
3. Make a PR of this branch, and merge it.
4. Click "publish release", CI automatically makes a PyPI release (after the GitHub actions gets approval from the steering council) from all the wheel artifacts on the draft GitHub release.
5. Delete the `release/[versionname]` branch.
6. (optional) If the release is the first developmental pre-release for the current version, a new `[versionname]` branch can be made from `main`. If this is done, main can move on to the next release so that it isn't blocked until the final release. Subsequent dev releases (if any) and the final full release for this version should be based off this branch.
7. Make a new PR for the bump to the next development version (see [`2.5.9.dev1`](https://github.com/pygame-community/pygame-ce/pull/3911) as an example).
8. Talk about the release!
    - Discord
    - Reddit
    - X (Twitter)
    - Any other social media platforms
