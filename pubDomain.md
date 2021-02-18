## pubDomain

## Geonovum specific Pubdomains

The specification's publish domain, which is used to publish the specification on https://docs.geostandaarden.nl.

| *Abbrev*  | *Publish Domain* |
| :---      | :---      |
| bor       | Beheer Openbare Ruimte |
| bro       | Basisregistratie Ondergrond |
| imgeo     | IMGeo / BGT |
| kl        | Kabels en Leidingen |
| liv       | Landelijke Informatievoorziening Vastgoedgebruik |
| md        | Metadata |
| nen3610   | Basismodel NEN3610 |
| oov       | Openbare Orde en Veiligheid |
| ro        | Ruimtelijke Ordening |
| serv      | Services |
| tpod      | Standaarden Omgevingswet |
| visu      | Visualisatie |
| wp        | White Paper |


## Logius specific Pubdomains

The specification's publish domain, which is used to publish the specification on https://publicatie.centrumvoorstandaarden.nl.

| *Abbrev*  | *Publish Domain* |
| :---      | :---      |
| dk       | Digikoppeling<sup>1</sup> |
| api      | Api Standaarden |

<sup>1</sup> Het Digikoppeling (dk) pubDomain kent ook nog [subDomain](subDomain)s, zoals ebMS, WUS, REST APi enz.


## Example
```javascript
var respecConfig = {
  pubDomain: "md",
}
```