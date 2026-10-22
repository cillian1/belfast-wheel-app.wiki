# Updates and Releases

Updates to the Belfast Wheel are handled through a combination of automated workflows and manual processes.

## How Updates Work

When a change is pushed to the `main` branch, the `version.json` file is updated. This file is checked by every phone on launch. If the `game` version in `version.json` is newer than the installed one, the phone downloads the new `game/index.html` file. If the `apk` version is newer, it downloads and opens the Android installer.

## The `update-N` Branch

All releases go through an `update-N` branch, where `N` is the release number. This branch is then merged into `main` after review.

## Bumping Versions and Release Notes

You should not bump versions or write release notes. This is handled by the release process.

## The `money` Rule

Before changing prizes, odds, stakes, the jackpot, or the wallet, you must post on Banter (#30) what you are changing and why. The PR for the change must have "money" in its title, a link to the Banter notice in its body, a fast-sim result, and one independent review before it can be merged.
