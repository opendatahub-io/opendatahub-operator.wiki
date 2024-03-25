This section provides information about our release schedule, versioning format, and the relationship between ODH versions and downstream RHOAI versions


## Release Cadence
**Schedule**: The ODH Operator follows a consistent release cadence of every **three weeks**. This schedule ensures regular updates and improvements to the Open Data Hub, providing you with the latest features and bug fixes.
## Versioning Format
For the ODH Operator, the versioning follows the format v2.y.z. Here's a quick breakdown:
- **v2**: Indicates the major version number.
- **y**: Represents the minor version, which increments with new features and significant changes.
- **z**: Denotes the patch version. Patch releases, known as z-stream releases, are exclusively issued to address blocker issues and critical bug fixes.
## Relationship Between ODH and RHOAI Versions
**Independence of Versions:** It's important to note that ODH versions do not correspond directly to downstream Red Hat OpenShift AI (RHOAI) versions. Consequently, there is no feature mapping between the versions released upstream (ODH) and those released downstream (RHOAI). This means that while both versions aim to provide robust updates, features and fixes in ODH releases may not directly translate to RHOAI releases, and vice versa.
## Accessing Releases
**Finding Releases:** You can access and review all Open Data Hub Operator releases through our [GitHub releases page](https://github.com/opendatahub-io/opendatahub-operator/releases). This page is your go-to resource for the latest versions, including detailed release notes for corresponding **components**.