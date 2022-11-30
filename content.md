# `content`

Content is een serie van key:value pairs. De keys zijn de namen van de markdown bestanden. Als value kan je eventueel CSS-classes toevoegen. Kijk voor uitleg en een lijst van mogelijke respec classes naar [de ReSpec documentatie](https://respec.org/docs/#css-classes). Als er geen class toegevoegd hoeft te worden is de value een lege string: `""`. 

## Example

```js "example": "adding markdown files to the content variable"
const content: {"ch01": "informative", "ch02": ""}
```
