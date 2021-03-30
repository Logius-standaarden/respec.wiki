# `emailComments` (nl_emailComments)

For Consultatieversies (specStatus="GN-CV" or specStatus="CV") there is a default text in the section "Status of this document" that contains an email address for feedback and comments on the document. By default the email address is ```geo-standaarden@geonovum.nl```. Use the option ```emailComments``` to set a different email address.

Both `emailComments` or `nl_emailComments` can be used.

Examples:

```javascript
var respecConfig = {
    specStatus: "GN-CV", // status must be GN-CV for the emailaddress to show up
    emailComments: 'different@example.com',
    ...
}
```

```javascript
var respecConfig = {
    specStatus: "CV", // status must be CV for the emailaddress to show up
    emailComments: 'digikoppeling@logius.nl',
    ...
}
```