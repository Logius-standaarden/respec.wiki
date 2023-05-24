# `edDraftURI`

The draft version URI can be optionally specified here. If omitted (recommended), the GitHub Pages URI will be deduced from [`github`](github).


## Example

```js
edDraftURI: ["github"],
latestVersion: ["nl_organisationPublishURL", "pubDomain", "/", "shortName", "/"],
thisVersion: ["nl_organisationPublishURL", "pubDomain", "/", "specStatus", "-", "specType", "-", "shortName", "-", "publishDate"],
prevVersion: ["nl_organisationPublishURL", "pubDomain", "/", "previousMaturity", "-", "specType", "-", "shortName", "-", "previousPublishDate"],
```
