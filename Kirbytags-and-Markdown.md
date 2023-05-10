# Kirbytags

In every textbox, Tags can be used additionally to Markdown, to insert special features inside the text.

**Linked keyword**<br />
`(keyword: Key Word)`

**Linked date**<br />
`(date: 1990s)`<br />
`(date: 1999)`<br />
`(date: 1999-12)`<br />
`(date: 1999-12-31)`

More on [date formatting](https://github.com/centre-for-documentary-architecture/documentary-architecture/wiki/Date-formatting)

**Link external website**<br />
`(link: https://wikipedia.org)`<br />
`(link: https://wikipedia.org text: Wiki)`

**Link internal page or archive item**<br />
`(link: path/entity-slug-or-filename)`<br />
`(link: path/entity-slug-or-filename text: Titel)`

The link text will be auto generated or can be specified using the `text:` attribute.

If you want to just link to the image instead of actually inserting it, use the `(link: )` tag above.

⚠️The dashes after the first bracket (`-`link: ) must be removed in order for the magic to happen, like `(link: ...`

# Markdown

In every textbox, Markdown syntax can be used to format text. Since the overall design of the website content shall not be controlled with crazy markdown usage, it is recommend to only use a limited range of features. Some of them are:

**Italic:** `*asterisks*`