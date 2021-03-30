# `nl_github`

Respec will use the the config option [`github`](github) to associate your specification with a repository on GitHub. This automatically generates links for the a.o issueBase and revision history. 

However, in the Dutch situation we sometimes host a repository at another location than its issue base. This particular use case is in effect for the  [API Design Rules](https://publicatie.centrumvoorstandaarden.nl/api/adr/).

To implement this specific setting, you can make use of the  `nl_github` option. Note that the use of [github](github) is still necessary.

```js "example": "Set nl_gitHub options"
var respecConfig = {
      github: "https://github.com/Logius-standaarden/API-Design-Rules",
      ...
      nl_github: {
        issueBase: "https://github.com/Geonovum/KP-APIs/issues/",
        revision: "https://github.com/Logius-standaarden/API-Design-Rules/commits/",
        pullrequests: "https://github.com/Logius-standaarden/API-Design-Rules/pulls/"
      },
    };
```

Next to `issueBase`, setting the `nl_github.revision` option will override the default addition by Respec of `'/gh-pages'` to the revision url.  
