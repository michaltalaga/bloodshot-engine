# bloodshot-engine

[Bloodshot](https://github.com/anomalyco/bloodshot) makes films from code, and building a film takes a compiler, a C compiler, FFmpeg and more. This repository packs all of it into one download for Windows and one for Linux, so that nothing needs to be installed. The `bloodshot` plugin of a [tAIverns](https://github.com/michaltalaga/taiverns) peon downloads the pack for its machine when a person turns it on.

Nothing here changes Bloodshot, or any of the programs packed with it: each release says what is in it and under which licence.

## Releases

Once a day, the Release workflow looks for a new version of Bloodshot. It packs it, makes a film with each pack on a clean machine through the plugin's own tests, and releases the two as `<Bloodshot's tag>-<build>`, with a `release.json` that says what is in the release. A peon whose plugin is on reads that file, and offers the new version to its person. Where a pack can't make the film, nothing is released, and peons stay at the version they have.

To pack a version again, as its next build, start the workflow by hand: Actions → Release → Run workflow.

## What is special in the packs

- **Microsoft's C headers and libraries aren't in the one for Windows,** as nobody may hand them on. It has [xwin](https://github.com/Jake-Shadle/xwin) instead, with which the peon fetches them from Microsoft.
- **`discard.c`** is linked into each film on Windows: it stands in for the `NUL` device, which Windows' sandbox refuses.
- **The one for Linux is a whole small system,** Ubuntu 24.04's, in which a film is built and run. `linux.Dockerfile` makes it.
