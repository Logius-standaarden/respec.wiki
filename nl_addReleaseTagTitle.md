# `nl_addReleaseTagTitle`

 This parameter will add the value of  `publishVersion` parameter to the document `<title>`. Addition will only take place when `specStatus` == 'DEF. If `publishVersion` is not present the git tag of the latest release - 'tag_name'  of the latest release -  to the document `<title>`. Only set `nl_addReleaseTagTitle` when a release has been created.

```javascript
var respecConfig = {
    nl_addReleaseTagTitle: true,
}
```