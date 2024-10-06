refs: https://gitlab.kitware.com/cmake/cmake/-/issues/24169

the "expected" keys for Info.plist have changed and sane default values are:

Here are the keys wrapped in markdown for easy reference:

- **`CFBundleExecutable`** - This has to match the output name of the binary, otherwise Xcode's automatic codesigning can fail.

- **`CFBundleIconFile`** - Commonly just set to AppIcon for use with an AppIcon.appiconset (either added directly as a target source or via an xcassets bundle), should match the name of the iconset from the Resources bundle directory.

- **`CFBundleIdentifier`** - The common identifier, e.g. `com.your-domain.your-app`.

- **`CFBundleInfoDictionaryVersion`** - Seems to be stuck at `6.0`.

- **`CFBundleName`** - Supposed to be a short (maximum 15 characters) name for the bundle, supposedly displayed in LaunchPad.

- **`CFBundleDisplayName`** - Full version of the bundle name.

- **`CFBundlePackageType`** - `APPL` for an application, `SEXT` for a system extension, `FMWK` for frameworks, and so on.

- **`CFBundleShortVersionString`** - This is the "new" key for the semantic version of an application, e.g. `2.1.5`.

- **`CFBundleVersion`** - This is akin to a build number which is commonly either an increasing integer or a short hash code (e.g., a local build number that increases with every CMake run, a CI runner ID, etc.).

- **`CFBundleSupportedPlatforms`** - Still `MacOSX` for macOS apps.

- **`LSMinimumSystemVersion`** - Should contain the `CMAKE_OSX_DEPLOYMENT_TARGET`.

- **`NSHumanReadableCopyright`** - Usually contains just the actual copyright string (e.g., "(c) 2012-2022 YOUR_NAME") but can also contain additional information.