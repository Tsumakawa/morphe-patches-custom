# morphe-patches-custom

Personal build of [Morphe Patches](https://github.com/MorpheApp/morphe-patches) with a small change to the YouTube Music "Third-party lyrics" patch.

The workflow checks the upstream releases every 6 hours, applies `local_changes.patch`, builds the patches file and publishes it as a release here. Add this repository as a patch source in Morphe Manager.

Changes in `local_changes.patch`:

- When every lookup fails, search by title alone (exact title and matching duration required). Fan uploads carry the uploader's channel as the artist, which vetoes every candidate.
- Inactive lines at 60% opacity instead of 35%; unsung words at 50%.

`metadata_regex.txt` is the "Metadata regex" setting used on the device (not part of the build).

Licensed under GPLv3 like the upstream project. See https://github.com/MorpheApp/morphe-patches/blob/main/LICENSE and NOTICE.
