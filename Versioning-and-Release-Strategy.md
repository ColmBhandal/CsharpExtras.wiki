# Overview

This page explains how we version this project and how we perform releases.

# Versioning

There are a number of types of versions that we will discuss here:
1. Release versions - these are the versions of "official" releases.
1. Pre-release versions - these are versions that we want to share, but flag as not yet ready for release.
1. Test versions - these are just automated versions that are stamped to intermediate builds which do not qualify for either release or pre-release.

## Release Versions: Semantic Versioning

For releases, this project follows the [semantic versioning specification](https://semver.org/).

Versions are in the `x.y.z` format where `x` is the major version, `y` is the minor version, and `z` is the patch version. This means that:
* The major version is incremented when a change is introduced that breaks backwards compatibility
* The minor version is incremented when new features are added that do not break backwards compatibility
* The patch version is incremented when an existing bug is fixed but no other new functionality is added

## Pre-Release Versions

A pre-release version is in the form `x.y.z-LABEL.w`. These versions are not official releases and do not adhere to semantic versioning. This means that between successive pre-release versions, there can be breaking changes, and this is not reflected via semantic versioning. Pre-release versioning largely follows the [Pre-Release Versions in NuGet Guidance](https://docs.microsoft.com/en-us/nuget/create-packages/prerelease-packages).

The `LABEL` part of a pre-release version follows alphabetical ordering (or reverse-alphabetical, depending on how you look at it). The `w` part is just a number that increases with successive versions. Note: the absence of any label is a released version and takes precedence over any pre-release versions. So for example, the following versions are ordered with the most recent first and the oldest last:
* 1.0.1
* 1.0.1-zzz
* 1.0.1-rc
* 1.0.1-open
* 1.0.1-beta.12
* 1.0.1-beta.5
* 1.0.1-beta
* 1.0.1-alpha.2
* 1.0.1-alpha

The `LABEL` part of a pre-release version will start at `alpha` for anything that's very unstable, then `beta` when there is more stability and `rc` for when we're almost ready to release and are just giving it some time in case some hidden bugs crop up. There may be in-between versions. As of 2021-12-14, we have not yet decided on a rigorous strategy for what labels to choose when. We may adopt such a strategy in future.

## Version Tracking: Release & Pre-Release

This project uses git tags to track versions for releases and pre-releases using the `vx.y.z` format (e.g. `v1.0.0`).

## Test Versions

These versions are not released. They are simply auto-generated versions that are stamped to the published NuGet packages of various builds so that somebody can download manually & differentiate versions from one another. A test version will simply look for the most recent release or pre-release tag and then suffix that with a dot and then the number of commits between that and the HEAD of the repo. So suppose our latest tag is `1.0.1-alpha.2`, and suppose we are 54 commits ahead of that tag. Then the build will stamp a version of `1.0.1-alpha.2.54`. Like pre-release versions, there is no semantic versioning or meaning to this number. It's just there to differentiate different NuGet packages that are archived as part of the CI/CD build.

# Releasing a New Version

While test versions are unreleased and are applied automatically by the CI/CD build, pre-release and release versions must be added manually. To release a new version, use the [GitHub releases](https://github.com/ColmBhandal/CsharpExtras/releases) feature to create a new release. If it's a pre-release, then select that checkbox on the GitHub page.

## Create a Tag

**First Pre-release After Release**

If you are creating a pre-release after an existing release, then the pre-release should always be for the next release. Pre-releases shouldn't be created for patches, so either the major or minor version of the semantic version should be incremented. So for example, if the existing version is `v1.0.1`, then 

**Subsequent Pre-releases**

If this is a pre-release, then increment either the `label` or the version number after the label. The label should be incremented if this release represents a shift in the stability of the version. Otherwise just update the version number. So for example:

**Subsequent Pre-release: Semantic Version Update**

Sometimes, a pre-release version might leap to another pre-release version with a new semantic version. This would happen if, for example, a BREAKING change was introduced to the API, whereas up to this point no BREAKING changes were released.

**Releases: Major and Minor**

Except for patches, a release tag should only be created if there is an existing, stable pre-release tag there. So for example, if the tag `v2.3.0-rc` is there, then we are ready to release, and the release version would be `v2.3.0`.

**Releases: Patch**

Patch versions should be applied to a previous released version. So in this case you need to:
1. Checkout the previous release's tag
1. Create a branch off that tag & make your changes
1. Create a PR to develop (to feed the changes upstream)

The commit you want to tag with the patch version in this case is the commit that was merged into develop **not** develop itself (which may contain unreleased/breaking changes).


