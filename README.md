# Edel OS apps

The app repository of [Edel OS](https://github.com/alimardon123/edel): apps from Alpine Linux, each packaged as a Flatpak that carries its own libraries, rebuilt every month from Alpine's newest stable release.

Nothing is built from code kept here. The list of apps and everything that builds, tests and signs them is in [edel, `ci/alpine-apps/`](https://github.com/alimardon123/edel/tree/main/ci/alpine-apps); this repository holds only what comes out:

- **The apps**, on this repository's GitHub Pages, for Flatpak: `https://alimardon123.github.io/edel-apps/edel-apps.flatpakrepo`. Each app keeps the build before, so an update can be undone.
- **Every older version**, in the [releases](https://github.com/alimardon123/edel-apps/releases), listed in `https://alimardon123.github.io/edel-apps/archive.toml`. Old versions keep old security holes, so machines never update from there.

An app that fails its tests keeps the version already published, while the others update.
