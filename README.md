# HuyRepo

Personal Cydia/APT repository for iOS tweaks.

## Add this source in Cydia

`https://huyzen-dev.github.io/HuyRepo/`

This is a **flat repository**. The package indexes and Release file are published at the repository root:

- `Packages`
- `Packages.gz`
- `Release`

Packages are built automatically from the `debs/` folder whenever changes are pushed to the `main` branch.

For an iPhone running iOS 12, packages still need to be compatible with the device and firmware. A successful repository refresh does not guarantee that every listed tweak is compatible.
