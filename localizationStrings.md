# `localizationStrings`

LocalisationStrings is a series of javascript objects which are used to provide translations for words and phrases used in the template. What translation is used depends on the ```<html lang="nl">``` tag.

## Example

```js
localizationStrings: {
	en: {
		wv: "Draft",
		cv: "Recommendation",
		vv: "Proposed recommendation",
		def: "Definitive version",
		basis: "Document",
		eo: "Outdated version",
		tg: "Rescinded version",
		no: "Norm",
		st: "Standard",
		im: "Information model",
		pr: "Guideline",
		hr: "Guide",
		wa: "Proposed recommendation",
		al: "General",
		bd: "Governance documentation",
		bp: "Best practice",
	},
	nl: {
		wv: "Werkversie",
		cv: "Consultatieversie",
		vv: "Versie ter vaststelling",
		def: "Vastgestelde versie",
		basis: "Document",
		eo: "Verouderde versie",
		tg: "Teruggetrokken versie",
		no: "Norm",
		st: "Standaard",
		im: "Informatiemodel",
		pr: "Praktijkrichtlijn",
		hr: "Handreiking",
		wa: "Werkafspraak",
		al: "Algemeen",
		bd: "Beheerdocumentatie",
		bp: "Best practice",
	},
}
```
