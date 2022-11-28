# `localizationStrings`

LocalisationStrings is a series of javascript objects which are used to provide translations for words and phrases used in the template. What translation is used depends on the ```<html lang="nl">``` tag.

## Example

```js "example": "adding translations to template words and phrases"
const localizationStrings = {
  en: {
    sotd: "Status of This Document",
    wv: "Draft",
    cv: "Recommendation",
  },
  nl: {
    sotd: "Status van dit document",
    wv: "Werkversie",
    cv: "Consultatieversie",
  },
};
```
