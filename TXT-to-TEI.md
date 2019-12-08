This page contains suggestions to improve the import of TXT files and its conversion into TEI. 

### Exporting TXT to TEI

When exporting a .txt file as TEI, a select set of metadata fields are converted to header tags. Currently, these are:

- author and title are converted to `titleStmt` -> `title` (e.g. `<title>Homer: The Odyssey<title>`)
- document owner is converted to `titleStmt` -> `author`
- upload date becomes `publicationStmt` -> `<p><date>yyyy-MM-dd</date></p>`
- the following metadata is included in the `sourceDesc` element: 
  - URL of the document in Recogito
  - author and title (repeated from `titleStmt` -> `title`)
  - date provided for the source document
- the following metadata is included in `profileDesc`:
  - language
  - relations
- Finally, the `encodingDesc` includes another reference to the document URL in Recogito.

Full example (`teiHeader` only!):

```xml
<teiHeader>
  <fileDesc>
    <titleStmt>
      <title>Homer:  The Odyssey</title>
      <author>rainer</author>
    </titleStmt>
    <publicationStmt>
      <p><date>2016-07-21</date></p>             
    </publicationStmt>
    <sourceDesc>
      <bibl source="https://recogito.pelagios.org/document/fb2f3hm1ihnwgn"/>
      <biblStruct>
        <monogr>
          <author>Homer</author>
          <title>The Odyssey</title>
          <imprint><date>800-700 BC</date></imprint>  
        </monogr>
      </biblStruct>
    </sourceDesc>
  </fileDesc>
  <profileDesc>
    <langUsage>
      <language ident="grc"/>
    </langUsage>        
  </profileDesc>
  <encodingDesc>
    <projectDesc><p>Downloaded from https://recogito.pelagios.org/</p></projectDesc>
  </encodingDesc>
</teiHeader>
``` 



### Date

In the TEI exported document, the `date` element is filled with the value of the (user-defined) "date" metadata field. One problem we found is that `date` was nested in a `p` element. Rainer asked in a issue the following questions: what kind(s) of date(s) do we want to include in the TEI (metadata file, time of upload to Recogito), and how do we best encode them? We agreed that the date should be part of the `biblStruct` when exporting a TEI file. Rainer implemented the change in the codebase, so this change should go live with the next server update. _(Note: done. Server updates are very frequent, at least once a week.)_

### Paragraphs

The team suggested that it  would be useful to automatically divide the `body` into `p` elements. The best way to achieve this would be to insert paragraph tags when the parser finds one or more new line characters after a point. Rainer opened a new ticket in Pelagios repository.

### Notes

Recogito stores some information (e.g. responsability ) in `note`. These are placed outside the elements they refer to -- as a following-sibling. However, it might be useful to add a `@target` attribute pointing to the corresponding `@xml:id` to make it easier to identify the reference. Rainer is considering this change. _(Note: done.)_

### Places and people

When annotating places and people's names, Recogito represents this information with `placeName` and `persName` and generates automatically a `@xml:id`. Place names are linked to some external reference with the attribute `@ref`. The only way to identify two places as the same is through this attribute. 

It was discussed if we can safely assume in general that the links are meant to connect the entities (`@ref`) rather than the annotated instances (`@xml:id`). We reached the conclusion that it would be good to create `listPlace` and `listPerson` elements. This change would avoid using different identifiers each time the same entity appears in the text; in other words, we could use just the `@ref` attribute to direct to the `@xml:id` of the element in the list and, thus, identify properly that two or more occurrences in the text refer to the same entity. This change, however, needs to be discussed by Pelagios and it may become a future deployment since it may require disambiguation using VIAF or another authority file.

Something similar happens with the tags provided by editors when annotating people. At present Recogito stores values in an attribute `@ana` (for example, `ana="Duke,Count,Nobleman,Military"`). According to the TEI Guidelines, the value of this attribute should be a pointer that points to a taxonomy. Rainer will consider the implementation of a taxonomy in the long term.