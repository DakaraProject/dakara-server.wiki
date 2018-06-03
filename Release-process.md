# Release a new Dakara server version

## Create the new version

Move to the `develop` branch and pull.
If there are cosmetic modifications to perform on the changelog file, do it now.
Call the bump version script:

```bash
./bump_version.sh 0.0.0
```

with the according version number (without 'v').

Push the version commit and its tag:

```bash
git push
git push origin 0.0.0
```

with the according version number.

Move to the `master` branch and merge `develop` into it.
The push.

## Create the release

Call the script to create the archive:

```bash
./create_archive.sh 0.0.0 9.9.9
```

with `0.0.0` the according version number and `9.9.9` the corresponding Dakara web client version number.

On GitHub, draft a new release, set the version number with the created tag ("Existing tag" should read).
Set the release title with "Version 0.0.0" (with number, you get it?).
Copy-paste corresponding section of the changelog file in the release description.
Add the created archive file.

You can now publish the release.