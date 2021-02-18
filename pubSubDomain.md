
## pubSubdomain

## Geonovum specific pubSubdomains

*subDomains are not applicable for Geonovum*


## Logius specific pubSubdomains

The specification's publish *sub*domain, which is used to publish the specification on https://publicatie.centrumvoorstandaarden.nl.

| *pubDomain*  | *Abbrev*   | *Publish Domain* |
| :---         | :---       | :---      |
| api          | oauth      | NL GOV Assurance profile for OAuth 2.0 |
| api          | adr        | API Design Rules |
| dk           | arch       | Architectuur |
| dk           | ebms       | ebMS2     |
| dk           | wus        | WUS       |
| dk           | gb         | Grote Berichten |
| dk           | beveilig   | Beveiligingsstandaarden en -Voorschriften |
| dk           | actueel    | Overzicht Actuele Documentatie en voorschriften  |
| dk           | idauth     | Identificatie en Authenticatie   |
| dk           | beheer     | Beheermodel en Releasebeleid   |
| dk           | bpebms     | Best Practices ebMS2 |
| dk           | bpwus      | Best Practices WUS |
| dk           | bpgb       | Best Practices Grote Berichten |
| dk           | gbachtcert | Gebruik en Achtergronden Certificaten |
| dk           | watisdk    | Wat is Digikoppeling? |
| dk           | oin        | OIN stelsel |

## Example

```javascript
var respecConfig = {
  pubDomain: "dk",
  pubSubDomain: "ebms",
}
```

Based on the example settings Respec will generate the following links in the header:

``` HTML
Latest published version: 
    https://publicatie.centrumvoorstandaarden.nl/dk/ebms/
    // https://{Organisation Publishing Server URL}/{pubDomain}/{pubSubDomain}/
```
