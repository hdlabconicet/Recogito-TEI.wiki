Welcome to the Recogito-TEI wiki!

This page is meant to collect the main suggestions and decisions taken after discussing them on our Issues page.

## Context

When exporting a .txt file as TEI, a select set of metadata fields are converted to header tags. This needs further documentation.

When exporting a .tei.xml (i.e. originally uploaded as TEI) as TEI, Recogito makes no change to whatever was in the original TEI header fields. Exporting the file will return the original header as it was.

When importing a .tei.xml file, Recogito will not parse the original header, nor pick that information up for the internal metadata (title, author, etc.). It potentially could do that (with a bit of extra development), and merge changes made in the Recogito UI back into the original TEI.


## Importing TEI / Exporting TEI
To summarize:
- https://github.com/hdcaicyt/Recogito-TEI/issues/18
- https://github.com/hdcaicyt/Recogito-TEI/issues/19

  





 







