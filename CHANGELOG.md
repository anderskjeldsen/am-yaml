# am-yaml changelog

The YAML parser V2's package loader uses to read every package.yml. Redmine
numbers are issues in the private tracker.

## [Unreleased]

### Fixed

- **A block-sequence item containing `:` without a following space is a plain string, not a mapping.** (2026-12-21, Redmine #843). `parseSequenceAt` treated any colon in a `- ` item as an inline mapping, so `- /host/run.uae:/conf/run.uae:ro` and `- https://example.org/x` became objects and `YamlArray.getString` threw "YamlValue is not a string"; quoting the item did not help because the colon check ran before scalar/quote handling. The same unchecked `indexOf(":")` sat in `parseValue` and `processMappingLine`. All three now use one `findMappingColon` helper implementing the YAML 1.2 rule: a colon is the mapping indicator only when followed by a space, a tab or the end of the line, and never inside single or double quotes. A trailing colon still opens a nested block, and `key: value` items in sequences are still mappings. Checks: am-yaml suite 17/17 under v1 and V2 (9 new tests); all 548 package.yml files in this environment dump identically under the old and new parser except am-lang-core's docker `commands:` items, which the old parser mis-read as mappings (the same bug) and which V2 does not consume — v1 reads them as strings, as the new parser does.
