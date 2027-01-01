# bloodshot-engine

[Bloodshot](https://github.com/anomalyco/bloodshot) makes films from code, and building a film takes a compiler, a C compiler, FFmpeg and more. This repository packs all of it into one download for Windows and one for Linux, so that nothing needs to be installed. The `bloodshot` plugin of a [tAIverns](https://github.com/michaltalaga/taiverns) peon downloads the pack for its machine when it is turned on.

Nothing here changes Bloodshot, or any of the programs packed with it: each release says what is in it and under which licence.

## A new release

When Bloodshot has a version worth moving to:

1. Start Actions → Release → Run workflow, with Bloodshot's tag. It packs both, makes a film with each on a clean machine through the plugin's own tests, and releases them as `<Bloodshot's tag>-<build>`.
2. Put the tag, and each file's sha256 and size, which the run's page shows, into the plugin's `release.json` in tAIverns.

## What is special in the packs

- **Microsoft's C headers and libraries aren't in the one for Windows,** as nobody may hand them on. It has [xwin](https://github.com/Jake-Shadle/xwin) instead, with which the peon fetches them from Microsoft.
- **`discard.c`** is linked into each film on Windows: it stands in for the `NUL` device, which Windows' sandbox refuses.
- **The one for Linux is a whole small system,** Ubuntu 24.04's, in which a film is built and run. `linux.Dockerfile` makes it.
