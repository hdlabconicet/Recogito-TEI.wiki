This page contains suggestions to improve the import of TEI files for annotation purposes. 

### Retrievement of metada from `teiHeader`
At present metadata from TEI is not retrieved in Recogito Settings. When importing a .tei.xml file, Recogito will not parse the original header, nor pick that information up for the internal metadata (title, author, etc.). We strongly suggest to develop this feature in order to improve the user experience and increase the integration between TEI metadata and Recogito metadata settings (Dublin Core?).

### Exporting TEI 
We encountered a nullpointer error when exporting as TEI. Rainer fixed this bug and now it is working again.

### Representation of mentioned places and people
As discussed in the page dedicated to the import of plain text, Recogito represents each occurrence in a text of a named entity with `persName` or `placeName`. While places are disambiguated using gazetteers, named people are not. We strongly recommend representing these entities with `person` and `place` in the header, assign them a unique identifier and refer to these elements using a pointer in the occurrence. 
 