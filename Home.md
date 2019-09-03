Welcome to the Recogito-TEI wiki!

This page is meant to collect the main suggestions and decisions taken after discussing them on our Issues page.

## Context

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


When exporting a .tei.xml (i.e. originally uploaded as TEI) as TEI, Recogito makes no change to whatever was in the original TEI header fields. Exporting the file will return the original header as it was.

When importing a .tei.xml file, Recogito will not parse the original header, nor pick that information up for the internal metadata (title, author, etc.). It potentially could do that (with a bit of extra development), and merge changes made in the Recogito UI back into the original TEI.





 







