# `governanceTypeText`

This option is used to add an object that contains different translations for the text that changes based on the selected [govTextCode](govTextCode)

What language is used is determent by ```<html lang="nl">``` in ```index.html```


## Example

```js "example": "adding translations to governanctTypeText"
const respecConfig = {
  governanceTypeText: {
    nl: {
      aa: `De programmaraad van Geonovum heeft deze standaard goedgekeurd.`,
      bb: `De programmaraad van Geonovum beoordeelt dit definitief concept. Keurt zij het goed, dan is er een nieuwe standaard.`,
      cc: `Dit is de definitieve versie van de praktijkrichtlijn. Een praktijkrichtlijn is een product dat informatie geeft, vaak met een technisch karakter, dat nodig is voor het toepassen van een standaard. Een praktijkrichtlijn hoort altijd bij een standaard/norm.`,
      dd: `Het OBDO heeft op advies van het Forum Standaardisatie deze versie vastgesteld.`,
    },
    en: {
      aa: `The Geonovum program council has approved this standard.`,
      bb: `The Geonovum program council assesses this final concept. If they approve, then there is a new standard.`,
      cc: `This is the final version of the practice guideline. A practice guideline is a product that provides information, often of a technical nature, that is necessary for the application of a standard. A practical guideline always belongs to a standard/norm.`,
      dd: `The OBDO has adopted this version on the advice of the Standardization Forum.`,
    },
  }
}
```
