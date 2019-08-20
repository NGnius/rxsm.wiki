# Format

The version number follows the following format:

    Major.Minor.Revision

**Major** is a number indicating the major release. A major release includes breaking changes since the last major release. A major release indicates that major features were added.

**Minor** is a number indicating the minor release. A minor release may include small breaking changes since the last minor release. A minor release indicates that minor features were added.

**Revision** is a number indicating the build. If a revision does not add any significant features, a letter can be used along with the last revision number. A revision does not include any breaking changes since the last revision. A revision release indicates that features were improved.

A single 0 in any place is treated like null or nil. This can be used to indicate that the specific version (the version without all numbers to the left of it) does not exist.

# Example

`v0.0.2a`

This is not a revision of a minor nor major release (revision of v0.0), and a bugfix revision of v0.0.2. v0.0.2a does not add any notable features. This version's full version information is as follows:
* Major version: none
* Minor version: none
* Revision: 2a

`v1.0.3`

This is a revision of a major release (revision of v1.0). This revision is not of a minor release. v1.0.3 does not add any notable features that aren't already present in the v1 major version.


