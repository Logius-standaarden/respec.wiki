# `content`

Content is a serie of key:value pairs. The keys are the names of the markdown files. If you want to add a CSS-class to the file you can add the name of the class as the value of the pair. For examples of the classes look at [the ReSpec documentation](https://respec.org/docs/#css-classes). If you don't want to add a class you can give the pair an empty string: `""`. The order of the pairs in the object determines the order of the chapters in the final document.

## Example

```js "example": "adding markdown files to the content variable"
const content: {"ch01": "informative", "ch02": ""}
```
