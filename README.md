# HuyRepo

Personal Cydia/APT repository for iOS tweaks.

## Add this source in Cydia

`https://huyzen-dev.github.io/HuyRepo/`

This is a **flat repository**. Add the URL above as the source in Cydia. Its APT distribution offset is `./`; do not add the GitHub repository URL or the account homepage URL.

The published root contains:

- `Release`
- `Packages`
- `Packages.gz`
- `Packages.bz2`
- `debs/`

Packages are generated automatically from the `debs/` folder whenever changes are pushed to the `main` branch. The workflow checks package-index consistency, unique package identifiers, architecture values, package paths, and Release metadata before publishing GitHub Pages.

All package records currently use the `iphoneos-arm` architecture. This does **not** guarantee that every tweak is compatible with every iOS version or device. Check each package's firmware requirements and dependencies before installing it.
