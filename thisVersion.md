# `thisVersion`

The permalink of this version of the document can be specified here.
An array of strings can be provided.
If the string is an entity name from `respecConfig`, the value will be used.
If not, the string will be used verbatim.

The values of `publishDate` and `previousPublishDate` are formated as YYYY-MM-DD.

## Example

```js
edDraftURI: ["github"],
latestVersion: ["nl_organisationPublishURL", "pubDomain", "/", "shortName", "/"],
thisVersion: ["nl_organisationPublishURL", "pubDomain", "/", "specStatus", "-", "specType", "-", "shortName", "-", "publishDate"],
prevVersion: ["nl_organisationPublishURL", "pubDomain", "/", "previousMaturity", "-", "specType", "-", "shortName", "-", "previousPublishDate"],
```
