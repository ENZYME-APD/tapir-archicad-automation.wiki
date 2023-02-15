_This document is in proposal state at the moment._

# Versioning

All three packages has the same version. The version number builds up from three parts:
* **Major version:** Increased in case of fundamental or breaking changes. Should happen very rarely.
* **Minor version:** Increased in case of reaching a [development milestone](https://github.com/orgs/ENZYME-APD/projects/4).
* **Patch version:** Can be increased constantly for smaller and backward-compatible changes. This is a good tool to make the latest version available for users as often as possible.

The repository always contains the upcoming version number, and users are able to get the latest published version from the [releases page](https://github.com/ENZYME-APD/tapir-archicad-automation/releases).

# Publishing a release

Follow these steps to publish a new release. If you need to publish a major or minor release, don't forget to modify the version by following the steps in the next section. If it's a patch release, the version number is probably already updated.

1. Create a tag on GitHub named after the current version number (for example `1.2.3`).
2. Wait for all [GitHub actions](https://github.com/ENZYME-APD/tapir-archicad-automation/actions) to finish. A draft release will be created automatically.
3. Go to the [releases page](https://github.com/ENZYME-APD/tapir-archicad-automation/releases) and publish the release.
4. Increment the patch part of the version number by following the steps in the next section.

# Incrementing the version number

1. Modify the version number in the `tools/package_info.json` file.
2. Run the `tools/update_version.py` script to update the version in all components.
3. Commit the changes.
