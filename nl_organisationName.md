# `nl_organisationName`

This option is used for some organisation specific values (governance related ) and impacts content generated for the Header and Sotd (status of this document).
  
Currently supported:

- Logius 
- Geonovum (default) 


```js "example": "set organisation name to 'Logius'"
var respecConfig = {
  nl_organisationName: "Logius",
};
```

```js "example": "set organisation name to 'Geonovum'"
var respecConfig = {
  nl_organisationName: "Geonovum",
};
```