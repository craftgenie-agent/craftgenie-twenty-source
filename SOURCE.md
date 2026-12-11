# Source of `ghcr.io/craftgenie-agent/craftgenie-twenty:sha-f9025ef6e143772f1a187eac0bec5876bca49355`

This tree is the complete corresponding source of that container image: Twenty CRM
**v2.65.0** ([twentyhq/twenty](https://github.com/twentyhq/twenty), built on
upstream tag `twenty/v2.65.0`) with CraftGenie's changes.

- **Licence:** AGPL-3.0 (see `LICENSE`), except files marked `/* @license Enterprise */`,
  which are under Twenty's commercial licence and which CraftGenie has not modified, and
  packages that carry their own licence (MIT).
- **What CraftGenie changed:** every changed file carries a `FORK:` marker
  (`git grep -n "FORK:"`).
- **Build:** `docker build -f packages/twenty-docker/twenty/Dockerfile --target twenty --build-arg APP_VERSION=v2.65.0 .`
- **Left out:** the GitHub Actions workflows (`.github/workflows/`, upstream's and
  CraftGenie's: CI, not the program) and CraftGenie's internal development notes. None of
  them is needed to build, run or modify the program; the Dockerfile and build scripts
  are all here.

CraftGenie commit: `f9025ef6e143772f1a187eac0bec5876bca49355`.
