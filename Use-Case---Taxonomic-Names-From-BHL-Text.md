## Use Case - Taxonomic Names from Biodiversity Heritage Library (BHL) Texts

The Biodiversity Heritage Library (BHL, https://biodiversitylibrary.org) scans pages (~60M pages across ~250k items/books as of May 2019) of historic biodiversity works and produces digital page images. These images are processed by character recognition software and a text file per page image is created (ocr text alone ~200GB). These page texts are then indexed by software of the Global Names Architecture (see http://globalnames.org) project. This software suite help detect taxonomic names to build a name index. This name index is then used by BHL (and their users) to find pages (and works) by specific taxonomic names. The name index is incorporated in the BHL websites to assist in web searches.  

At the time of writing, the text corpus is stored in individual files on a file system. These files can be retrieved via a web API using an api key (technically the API is *not* an [open service](https://about.biodiversitylibrary.org/tools-and-services/developer-and-data-tools/)). If the entire corpus is needed, mannual steps are required to transfer the millions of files to a separate location. The tables that make up BHL indexes (including the name indexes) are available via https://www.biodiversitylibrary.org/data/data.zip . For more access methods, see https://about.biodiversitylibrary.org/tools-and-services/developer-and-data-tools/ .  

Global names currently (May 2019) uses a 2016 copy of the BHL text as a training set. To index the current BHL corpus, Global Names tools are transferred to the BHL infrastructure. In that infrastructure, a name index is built using all the texts available on a single local filesystem . With this, there's no need to transfer all of BHL to a remote (e.g., Global Names) infrastructure to rebuild the BHL name index.

## Contact

Dmitry Mozzherin

## Links

http://globalnames.org/bibliography/
https://biodiversitylibrary.org
