# [com.nitrokey.nitrokey-app2](https://flathub.org/en/apps/com.nitrokey.nitrokey-app2)

This repository contains the Flatpak builder for [nitrokey-app2](https://github.com/Nitrokey/nitrokey-app2).

## Branches

Changes to the `master` branch are automatically deployed to Flathub.
Changes to the `beta` branch are automatically deployed to the [Flathub Beta repository](https://docs.flathub.org/docs/for-users/installation#flathub-beta-repository).

> [!NOTE]
> Normally, PRs should target the `beta` branch.
> Please make sure that the `master` and `beta` branches do not diverge.
> If they don’t point to the same commit, `master` should be a parent of `beta`.

## How To Update

* run `./update.sh <target>` with `<target>` being a branch, tag or commit 
* run `make` to (re)-create all needed files
* run `make pkg` to test the build
* run `make lint` to check for linting issues
