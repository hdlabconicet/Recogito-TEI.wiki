This page contains suggestions to improve the import of TEI files for annotation purposes. 

### Retrievement of metada from `teiHeader`
At present metadata from TEI is not retrieved in Recogito Settings. When importing a .tei.xml file, Recogito will not parse the original header, nor pick that information up for the internal metadata (title, author, etc.). We strongly suggest to develop this feature in order to improve the user experience and increase the integration between TEI metadata and Recogito metadata settings (Dublin Core?).

### Exporting TEI 
We encountered a nullpointer error when exporting as TEI. Rainer fixed this bug and now it is working again.
 