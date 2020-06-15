# Versioning

## Semantic Versioning

This project follows the [semantic versioning specification](https://semver.org/).

Versions are in the `x.y.z` format where `x` is the major version, `y` is the minor version, and `z` is the patch version. This means that:
* The major version is incremented when a change is introduced that breaks backwards compatibility
* The minor version is incremented when new features are added that do not break backwards compatibility
* The patch version is incremented when an existing bug is fixed but no other new functionality is added

## Version Tracking

This project uses git tags to track versions using the `vx.y.z` format (e.g. `v1.0.0`).

**To release a new version**

To release a new version, use the [GitHub releases](https://github.com/ColmBhandal/CsharpExtras/releases) feature to create a new release. This will automatically create a new tag in the git repository.

**Embed version in package**

The version number is not hard-coded in the project file and is instead injected into the `.csproj` file during the build process. This means that output NuPkg file will be embedded with the correct version without the need to manually modify the file.

For this process to work, the project must be build using the provided build scripts.

**Test builds**

It is possible to build test versions of the package without releasing a new version or creating a new tag. To do this, simply run the build scripts on the commit you want to compile. The build script will generate a version string with 4 digits `x.y.z.a`, where `x.y.z` is the last published release and `a` is the number of commits since that release.

The project uses GitHub actions to run tests and build a test versions automatically. You can view the output of the tests and download the compiled NuPkg files through the [actions](https://github.com/ColmBhandal/CsharpExtras/actions) screen.
