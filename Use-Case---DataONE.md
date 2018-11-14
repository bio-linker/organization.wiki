# Abstract

DataOne contains many scientific datasets that include biodiversity information. The metadata for these datasets might contain identifiers or identifying information that can be linked to other datasets in DataOne or to datasets in other infrastructures like iDigBio and GBIF. Understanding how much identifying information DataOne archivers choose to put in to metadata vs how much is available in the dataset itself can help inform archiving practices.

from Carl 2018-10-08 : 
"Re EML, there may be other identifiers beyond taxonomic name resolution that might be interesting; depends in part about how you define 'identifier'.  Most will be to documents and thus perhaps not that interesting (e.g. dataset or publication DOIs, or author/user identifiers).  more fine-grained stuff like units used in a given column can probably associated with a unique identifier (i.e. the stmml definitions).  Of course it would be nice if columns could also be associated with identifiers but I suspect this isn't possible in most cases.  

you can construct quite a number of  (sometimes questionable) occurrence records by parsing the taxonomic/geographic/temporal coverage elements from the metadata.  In some sense this means that geographic and temporal parts can also be associated with identifiers, at least in the xml schema sense, but not sure if that's in the scope of identifiers you are focusing on. "

# Points of contact

Carl Boettiger
UC Berkeley, Ropensci / Population Ecology / Open Data collaboration tools

# Related

Poelen, Jorrit H. (2018). A biodiversity dataset graph: DataONE (Version 0.0.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.1486279
