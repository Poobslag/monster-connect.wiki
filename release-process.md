# Weekly Releases
## Before releasing

Run `./bump-version.sh --release` to remove `-dev` from the current version number.

Run `./build.sh` to build and package the artifacts.

Add and push the resulting changes to GitHub with a comment like `Update version to 0.01`.


## Upload the files to GitHub

Navigate to the [Monster Connect releases page](https://github.com/Poobslag/monster-connect/releases) and **Draft a new release**.

Set the fields appropriately:

| Field | Value |
| - | - |
| Tag Version | v?.???? |
| Target | main |
| Release title | ?.???? |
| Description | A few paragraphs about what changed in this release |

Upload the Windows, Linux, Android and HTML5 releases to GitHub.

Announce the release on Discord.

## Upload the files to itch.io

Upload the Windows, Linux, Android and HTML5 releases to itch.io.

Create an itch.io development log.

## Prepare next development release

After the release has settled down, run `./bump-version.sh` to bump the version number to the next dev release.