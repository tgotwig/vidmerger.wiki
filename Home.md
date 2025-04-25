Welcome to the vidmerger wiki!

# Runbooks

## How to publish new versions

1. Update all old versions everywhere except in [CHANGELOG.md](https://github.com/tgotwig/vidmerger/blob/main/CHANGELOG.md) to `x.y.z`
1. Update the `body: |` content from [release.yml](https://github.com/tgotwig/vidmerger/blob/main/.github/workflows/release.yml) with the newest section of [CHANGELOG.md](https://github.com/tgotwig/vidmerger/blob/main/CHANGELOG.md).
1. Update `## [Unreleased]` to `## 🎉 [x-y-z] yyyy-mm-dd` but also keep the `Unreleased` line for the next iteration.
1. Create a commit `🔖 Update version to x.y.z` with a tag `x.y.z` and push them, this should trigger the [release](https://github.com/tgotwig/vidmerger/blob/main/.github/workflows/release.yml) action.
1. Review the new PRs in [homebrew-vidmerger](https://github.com/tgotwig/homebrew-vidmerger/pulls), [homebrew-linux-vidmerger](https://github.com/tgotwig/homebrew-linux-vidmerger/pulls) and merge them.
1. Remove the `draft`-flag from the new release [here](https://github.com/tgotwig/vidmerger/releases).
