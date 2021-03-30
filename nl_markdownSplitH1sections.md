# `nl_markdownSplitH1sections`


(Logius addition)

In principle Markdown documents are expected to contain a single `H1` heading:

```HTML
#heading title

or 

heading title
=============
```

By default, Respec will recognize only the first H1 header in a markdown document and 'demotes' H1 headers further on in the file to 'H2' headers. This has impact on the navigation sidebar.

Some authors prefer to have a single markdown document for a specification, using several H1 headers per section. To overcome the resulting navigation effect the `nl_markdownSplitH1sections` can be set to true.

```html "example": "split markdownfiles containing more than one H1 heading into sections"
<script>
  var respecConfig = {
    nl_markdownSplitH1sections: true,
  };
</script>

Internally this will have the following effect (in memory only, no impact on the actual files):

 <section data-format="markdown">
   # Hoofdstuk 1
   ## This is level 1.2
   This is a paragraph with some `code`.
   # Hoofdstuk 2
   ## This is level 2.2
 </section>

 into

 <section data-format="markdown">
   # Hoofdstuk 1
   ## This is level 1.2
   This is a paragraph with some `code`.
 </section>
 <section data-format="markdown">
   # Hoofdstuk 2
   ## This is level 2.2
 </section>
  ```
  