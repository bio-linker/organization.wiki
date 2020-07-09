previous notes https://github.com/bio-linker/organization/wiki/2020-06-17-Call-Notes

## Date / Time 
24 June 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/ (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research ques)tions (related by the SPNHC
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference) (e.g., brainstorm about paper that discusses the robustness of applying similarity hashes on combination with sha256 hashes and text extractors like Apache Tika . )
1. Discuss follow-up grant opportunities (related to paper #2, paper #3)
1. Code Potluck (you bring the code, we bring the data)
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 

## Action Items
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, Jose, ongoing) NSF directorates / programs for future grants
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records (morphed into TLSH)
1. (Michael, Jorrit, done) - add Digital Data presentation abstracts + slides + recordings to OSF
1. (Michael) - prepare NSF annual report
1. Include Tika/Lucene information in wiki

## Notes

Jose - about Ramona Walls / iSamples - "the return of the identifiers" - need to be aware of ongoing project. Related to extended digital object idea. Strong connection to ARK. 

Michael - provenance can help capture relationship between identifiers. GSID - to identify a physical sample, but it resolves to a  page with meta-data about the sample. How do you distinguish between the meta-data and the physical sample?  Assuming that the meta-data changes over time.

Jose - interpretation 1. extended specimen ~ physical specimen + associated meta-data 2. identifiers applicable in 
different situations: one for physical specimen and one for meta-data. 

Jose - about the Plale meeting, I'll be attending. 

Michael - about similarity hashes / indexing / calculation - started implementing "fuzzy" indexes. Jorrit did some prep work https://github.com/bio-guoda/preston/issues/68 .

Jorrit - there are other approaches besides ngrams that acknowledge position of value in the hash - see "fake words"

Jorrit - big picture: we have a graph that links cryptographic identifiers; we can add another layer on top of that that takes the same data and draws connections across datasets that are based on fuzzy relations ("soft provenance"). First step is to use Lucene to find lists of nearest neighbors, then use RDF to articulate those neighborhoods, then put the collected information in a store that can be searched/traversed/referenced

Jose - what are typical operations you can do on the "content-based" plane? For instance, if two datasets are similar, what are the differences? They use the merkle-tree to find difference in bitcoin. 

Jorrit - our operation is to say which datasets are identical/similar. When things are identical, we want to compare provenance. We can then say "we applied this operation on these two datasets, and this was our result"

Jose - another example: who uses my records? Or given "record A", which datasets have "record A" in it.

Jorrit - examples of what we can today: 1) "given this dataset, how many other exact copies are out there, and where do they come from?" 2) Do versioning by location and also by DOI (by proxy); "given this DOI, how many versions of this dataset have been seen?"

Jose - two classes of quesitons: 1) management questions: how to make sure we have the right dataset, etc. and 2) research questions that scientists might have: who's using records, records with certain properties. We need to talk about both

Jose - extracting records from datasets might require a canonical form for datasets; e.g. require that records be in a specific order

Jorrit - another practical application: filtered hashing. Apply taxonomic filters so that we only consider known taxonomic names, so we know for sure that the things we are indexing refer to established taxonomic concepts

Jose - should be careful to not get bogged down in reimplementing database functionality that already exists

<Jose leaves>

Jorrit - maybe we don't save the lucene index; maybe the input is provenance, the output is RDF relationships, and no one needs to know about the index

Jorrit - we can now "remote" local repositories
