# `labelText`

This option is used to add an object that contains different translations for the text that changes based on the selected [specType](specType) the text is used in the bar at the side of the document.

What language is used is determent by ```<html lang="nl">``` in ```index.html```

## Example

```js "example": "adding translations to governanctTypeText"
const respecConfig = {
  labelText: {
    nl: {
      def: `Definitieve versie`,
      wv: `Werkversie`,
      cv: `Goedgekeurde consultatieversie`,
      vv: `Definitief concept`,
      basis: "Geen officiële status",
    },
    en: {
      def: `Definitive version`,
      wv: `Working version`,
      cv: `Approved consultation version`,
      vv: `Final draft`,
      basis: `No official status`,
    }
  }
}
```
