Welcome to the documentary-architecture.org wiki!

## Glossary of places and entities

**Platform**<br />
This whole virtual place on which information is gathered, structured and made accessible.

**Website**<br />
The public display of the Platform.

**Kirby Panel**<br />
The private administration area, on which the Platform content is organised.

**Database**<br />
A virtual space in which all the platforms information exists.

**Entity**<br />
A single thing inside the database, that has it’s own page on the website.

**File**<br />
A type of entity, that represents an actual computer file that has been uploaded to the Database.

**Item**<br />
A type of entity, that represents a dataset or knowledge about something. Files can be used as evidence or illustration of this knowledge.

**Archive**<br />
A virtual space that holds File and Item entities as a part of non-editorial and scientific information.

**Collection**<br />
A type of entity that can group or showcase other entites and explain something about them or their relations. In contrast of Archived entites, collections can hold editorial content.

## Glossary of properties

**Property**<br />
A bit of information that describes a feature of its owner.

**Signature**<br />
Compound of the database path at which this entity is located and a encoded version (slug) of the title or filename. By this, an entity can be uniquely identified. The Signature corresponds with the URL of the entity.

URL: `https://domain.com/path/entity-slug-or-filename`<br />
Signature: `path/entity-slug-or-filename`

## Glossary of relations

**Context**<br />
Another entity that semantically provides context to the current entity. In many cases, an entities’ context would be something that has a higher global hierarchy.

**Contextualized**<br />
The redirected relation of contexts. In many cases, a contextualized entity has a higher level of detail and focuses on a specific feature of the current entity.

**Keyword**<br />
A Keyword is a term under which an entity can be found using search functionaliy.

## Working with Kirby

**Entity Status**<br />
All entities in Kirby can have 3 statuses:<br />
🌺 `draft`: not visible, cannot be linked to other entities.<br />
🌚 `unlisted`: only visible with a direct URL.<br />
🌳 `listed`: published on the website.<br />
All newly created entities are unlisted, indicated by the blue-grey dot.

**Titles, URLs, Signatures**<br />
Besides a title `Max Liebling House`, all entities have a URL `max-liebling-house`. The URL remains the same when renaming an Entity and you would have to manually do it. But be careful, this coul lead to possible broken links.

**Languages**<br />
All content should be provided in `english`, but can optionally be translated to `german`.

**Unsaved and locked pages**<br />
When you edit an entity, a orange bar at the bottom of the page appears that reminds you to save your work. As lang as you edit a page, it is locked for other users.

**Errors or something feels strange**<br />
Reloading the page often helps :) Or post it on Slack, if that doesn’t help.

## Language, Naming and Formatting

There are a lot of terms, to which apply formatting rules to make information more coherent and to simplify the way it can be found, queried and interlinked.

**Language**<br />
Use british english. Some basic information, including titles, can be translated to German.

**Peoples’ names**<br />
Firstname Familyname

**Dates**<br />
Day:     `YYYY-MM-DD`<br />
Month:   `YYYY-MM`<br />
Year:    `YYYY`

Years:   `YYYY-YYYY`<br />
Decade:  `YYY0s`<br />
Decades: `YYY0s-YYY0s`

**Filenames**<br />
{date}-{title-or-name}-{category-or-specification-or-number}.{ext}
Filenames should not be very long, ond only consist of `a-z` `0-9` `-`.

**Cities, Countries**<br />
Whenever possible, use the english name of a city or country. To undoubtly specify a country, use `ISO 3166-1 alpha-2` language codes.

## Kirbytags

In every textbox, Tags can be used additionally to Markdown, to insert special features inside the text.

**Linked keyword**<br />
`(keyword: Key Word)`

**Linked date**<br />
`(date: 1990s)`<br />
`(date: 1999)`<br />
`(date: 1999-12-31)`

**Link external website in new tab**<br />
`(link: https://wikipedia.org)`<br />
`(link: https://wikipedia.org text: Wiki)`

**Link entity using signature**<br />
`(link: path/entity-slug-or-filename)`<br />
`(link: path/entity-slug-or-filename text: Titel)`

The link text will be auto generated or can be specified using the `text:` attribute.

**Insert image into text:**<br />
`(image: archive/images/filename.jpg)`

If you want to just link to the image instead of actually inserting it, use the `(link: )` tag above.

**Linked source**<br />
`(source: archive/sources/...)`
*This works so far, but is planned to be extended with further functionality.* 

**Linked location**<br />
`(location: Location Title)`
The location tag can have many optional attributes like
`street`, `city`, `zip`, `country`, `lat`, `lon`, e.g:
`(location: Tel Aviv country: IL)`
`(location: Hidden Treasure lat: 32,83 lon: 12,87)`
See above for country codes.

⚠️The dashes after the first bracket (`-`link: ) must be removed in order for the magic to happen, like `(link: ...`

## Markdown

In every textbox, Markdown syntax can be used to format text. Since the overall design of the website content shall not be controlled with crazy markdown usage, it is recommend to only use a limited range of features. Some of them are:

**Italic:** `*asterisks*`

(To be extended when needed.)