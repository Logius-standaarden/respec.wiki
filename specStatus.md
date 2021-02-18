# `specStatus`

| Code  | Geonovum | Naam                                                                | Logius | *Must also include* |
| :---  |:---      |:---                                                                 |:---    |:--                  |
| WV    | GN-WV    | Werkversie                                                          | IO     | None                |
| CV    | GN-CV    | (Openbare) Consultatieversie                                        |        | None                |
| VV    | GN-VV    | Versie ter vaststelling                                             |        | None                |
| DEF   | GN-DEF   | Vastgestelde Versie (officieel gepubliceerd)                        | IG     | None                |
| EO    | --       | Versie verouderd/Einde ondersteuning/Vervangen door nieuwere versie | EO     | None                |
| TG    | --       | Teruggetrokken                                                      | TG     | None                |
| BASIS | GN-BASIS | Document "geen status" Just the basic template, not a specification.<br> Use this for public documentation produced by a group that has no current clear plan to be officially published |        | None                |



## Example

```javascript
var respecConfig = {
  specStatus: "WV",
}
```

Geonovum specStatuses can still be used: 

```javascript
var respecConfig = {
  specStatus: "GN-WV",
}
```
