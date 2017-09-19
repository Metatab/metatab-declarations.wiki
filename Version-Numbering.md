Metatab versioning can be a simple number or string, using the `Root.Version` term, or it can involve full [semantic versioning](http://semver.org/). Semantic versioning uses `Version.Major`, `Version.Minor`, and `Version.Patch`:

```
  Root.Version
  Version.Major: 5
  Version.Minor: 4
  Version.Patch: 2
```

If the Semantic Version terms are use, the `Root.Version` will be overwritten with a version number composed from them. 

For this use of semantic versioning, the "Public API" is the set of schemas in the `Schema` section. Backwards-incompatible changes, such as deleting or moving columns in a table, should result in a major version number increment. Adding columns to the end of a table, or adding tables, should result in a minor version number change. Any other changes increment the patch level. 

Adding resources with no change to the schema increments the patch. 

The patch level is not included in the package name

## Segments

Segmenting breaks a dataset into a series of files, such as a regular updates to a time series, or a full backup followed by incremental updates. Adding a segment updates the patch level. 

The segments are individual data files, so each segment gets a new resource. All of the previous segments must be wholly unchanged
