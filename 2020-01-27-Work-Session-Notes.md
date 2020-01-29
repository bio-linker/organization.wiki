## Worksession 27 Jan 2020 / 14:00 EST

Michael / Jorrit

Agenda:
  1. define digital specimen object references / and define digital specimen object
  2. GloBI parasite tracker connection (e.g., associated parasite-host specimen) - use case
  3. target submission journal 
  4. 
  
Action items:

1. (Michael) suggest improvements the data publication readme. 
2. (Michael) find example in provenance log speak that describes a dataset that changes both content and URL and connect this to the added benefits of having a NSid registry. 
3. (Michael) make a draft figure similar to the NSid figure (page 11. of whitepaper) that shows the current Preston provenance model, taking into account that datasets are collections of digital specimen objects and that a single digital specimen object can be seen as a dataset with only one record. 
4. (Jorrit) look for journals to resubmit our paper to

Notes:

(Jorrit) suggest to discuss journal to submit to in Wednesday meeting - I'll have a look around where biodiversity informatics folk publish in these days.

(Jorrit) just replied to a tweet - https://twitter.com/jhpoelen/status/1221840818748547072 . 

(Michael) might be helpful to improve the data publication descriptions to help reader understand how the preston data. .

(Jorrit) see also https://discourse.gbif.org/t/toward-reliable-biodiversity-dataset-references/1637/7 

(Jorrit) for example parasite-host dataset, see https://github.com/globalbioticinteractions/ummzi . 

(Jorrit) e.g.,  a parasite with catalog number UMMZI-156739 with taxonomic name Orchopeas leucopus (rodent flea)  was extracted from a host with catalog number UMMZ 53454 et al.  with taxonomic name Peromyscus maniculatus gracilis (deer mouse aka mouse on stilts). 

(Michael ) how would this translate into the NSid / digital specimen object concepts? 

(Jorrit) now we need a narrative and definition for NSId / Digital Specimen object. 

(Michael) definition of digital specimen object   ("The value of Natural Science Identifiers (NSId) to widen access to natural science collections") is related to "extended specimen"; the paper's defines "a digital specimen represents a physical specimen and links to data about that specimen" which includes 3 layers; Michael's sketchy interpretation:
- 1st layer: NSId (or other identifiers) and references to associated data <--- digital specimen
- 2nd layer: related data 
- 3rd layer: whatever references those data make

NSid is intended to be an archor to reference a digital specimen object. The motivation is to bridge the gap between digital specimen data an associated physical specimen. So, a digital specimen object can exist without a NSid, but an NSid is meaningless without an associated digital specimen object. A NSid is associated with one and only one digital specimen object. An NSid is managed by one and only one NSId registry affilated organization. This organization manages both the associated data (role as data repository) and the landing page that the NSid should resolve to (role as a web portal). The NSid registry is managed by one and only one umbrella organization. This NSid umbrella corp. is maintaining a registry that redirects NSid requests to the affilated member organization. This umbrella corp also manages the affilated member organization memberships. Said to solve the social-economical issues related to identifiers because it did so with DOI schemes. The umbrella corp brings people together and also organizes the funds needed to keep this architecture operational.

The main difference with NSid and a DOI is that it applies to a specific kind of digital object, namely a digital *specimen* object. 

(Jorrit) Why introduce a NSid in addition to DOIs? It seems that DOis already satisfy the requirements for NSids . So, in context of our work, NSids, DOIs and URLs can be used interchangeably. 

(Michael) the argument for NSId is that other domains have it, so why not natural sciences? 

(Jorrit) so, NSids are proposed to have a kind of DOI with a context (e.g., specimen / natural science) baked in. In this sense, a NSId can be seen as a DOI with a different prefix (e.g.. 20. instead of 10. )? with such prefix, you can have a rule saying any id that start with "20." related to something that occurred in nature.  NSid seems more of a political than a technological solution . 

(Jorrit) narrative: Barry and Erika have maintained a collection of parasites at University of Michigan since the 1970s. They use a combination of institution code, collection codes and catalog number to related digital specimen records to their physical counterparts (specimen). Barry and Erika are asked to register their specimen with the international NSid consortium. In order to do so, the university of michigan applied for membership with the NSid consortium and hires some software engineers to setup a server to handle directed NSid requests. Now, Barry and Erica work with the recently hired software engineers to figure out a mapping from the current identification schema to a NSId. Once the mapping has been created, an NSId is minted and registered for each and every parasite specimen in their collection. Upon registration, researchers from all over the world can resolve an NSId related to Barry/Erika collection by asking the NSid registry to redirect a NSId as long as the University of Michigan pays their bills and keeps the software engineers on staff. Barry and Erika are not yet using the NSids internally in their collection management system, but are maintaining the links from their collection managemnt system to NSIds. On transferring a physical specimen from University of Michigan to, lets say, the Field Museum, the NSid is somehow transfered to a different institution without changing the NSid. This means that the registrant prefix of the NSId is not allowed to change (e.g., University of Michigan has a specific prefix) and that University of Michigan is now responsible for redirecting a directed NSId. Alternatively, the central NSid registry keeps a specimen-by-specimen direct table so that hosting institutions can be assigned on the specimen level. 

(Michael) Whatever the tecnical implementation will end up being, it'll be driven by the global stakeholders. 

(Jorrit) How does the NSid fits in to our scheme of reliable references ? 

(Michael) How does the digital specimen / NSid and the associations that it references that have been assigned to it related to our scheme of reliable references? How do we reliably reference digital specimen object versions ?

(Jorrit) Because the NSid registry is said to contain associations with related specimen data, a reliable reference to a digital specimen object would be a record of a sampling of that data and resolve content mentioned in the digital registry.

(Michael) So we'd be versioning the metadata or associations to data. Need to ensure that we also version the resolved content of any unreliable references related to the associations. 

(Jorrit) So, in effect, reliable versions of digital specimen objects can be created by crawling NSid registry and resolve all related data references. So, the registry offer a snapshot of the current state of a NSid and associated dgital specimen object. The Preston archive (or similar) offers a historic reocrd of NSid and associated digital specimen object.

(Michael) Question: NSid paper talks about specimen objects linking to images, tissue samples, dna sequences? Are these images, samples, sequences part of GBIF networks? 

(Jorrit) Some GBIF records contains references to image, sample and sequences. 

(Michael) perhaps the different between our previous work (e.g., toward reliable dataset references) and this future work is that we'd keep of individual digital specimen object instead of collections of digital specimen objects. The other difference that the data is expected to be accessed in a slightly different way (e.g., not RSS feeds / DwC-A URLs, but some other mechanism).

(Jorrit) In addition to taking a Preston crawl approach, the registries themselves can keep track of the reliable version histories by generating provenance logs and referring to them using reliable references (e.g., hash-uris ) . But still, you'd want to make sure that the provenance logs are distributed and de-coupled from a specific internet location to facilitate continued access by decentralization.

(Jorrit) idea - use the NSid concept to easily access and resolve provenance logs. Let's say, a registry points to the most recent version of the digital specimen object using a hash-uri. Then, clients / researchers can resolve the complete history of a digital specimen object by traversing the provenance log history. This provenance log history would provide a trusted source of the hosting instutions perspective on the associated digital specimen object.

(Michael) Would the NSid be referenced inside a provenance log? 

(Jorrit) Yes. 

(Michael) Having an NSid fixes the issue where the dataset and URL change. When dataset get moved to a different location (URL), the old location is no longer tracked. 

(Jorrit) How can best package our current understanding of how digital specimen objects, NSId related to our upcoming paper "Toward reliable biodiversity digital specimen object references" ? 

(Michael) best to speak in context of the unlabed figure (page 11. of the NSId whitepaper) - ID in the middle and the refences pointing out. What happens when a reference is added / deleted / changed? What happens when the data that is being referenced changes?  

## Worksession 17 Jan 2020 

13:00 EST
Michael,  Jorrit

# 2020 Shopping list
1. NSId vs. Preston "whitepaper" - how do NSid (or older version lsid identifiers) fit into the "preston" philosophy
2. dataset level comparison with existing data (e.g., BHL, DataONE, GBIF, iDigBio)
3. record level comparison with existing data (same as above)
4. ideally all in context of real use cases (e.g., linking of host parasite records across instutional boundaries)
5. submit abstracts to conferences (June 2020 in Bloomington Indiana http://zoobenthos.com/digitaldata2020/;  Oct 2020 in Alexandria, VA; March 2020 Hong Kong Pragma; )
6. write paper 2 - running title "Toward Reliable Digital Specimen Reference"
7. respond to the GBIF comments on the preprint

# Notes

Michael - NSId - two starting points: (1) dataset identification (2) record data identification . 2 is a subset of 1.  NSId help to point to (every)things related a digital specimen. Datasets will keep updating whether or not the record data changes. A change in a single record changes the entire datasets. NSId should point to all datasets that contain the things related to a digital specimen (in context of dataset oriented repository). Requires examining each and every datasets and ensure linkage to the appropriate NSId . We need to have a way to have a link. Existing datasets do not have NSids in their records. How do we identify the records that are related to a NSId? In documentation - NSId encapsulate the existing data related to a digital specimen. What are the boundaries of a scope of an NSId? In the end, everything is connected.  Preston records the retrieval process of unique specimen objects across data network. In addition, preston records general processes like data linking or data similarity estimates. Recording a data linking process effectively groups related data that may become the context/scope of an NSId. 

Take all the data -> Apply MagicTM -> Data + similarity graphs -> assign NSId to closely related data elements on the digital specimen level. All steps can be recorded, distributed and cited using Preston provenance logs. 

The take all data can be a multiple thing like: 1. determine datasets with overlapping information 2. for datasets with overlapping information, drill into the records 3. for all selected records apply similarity algorithm. 

Preston provides a map , in time, of the digital space in which biodiversity data lives. The dimensions of this space are: hashes, time, URI (and their relationship?) ~ biodiversity data graph ~ things and their relationships. The idea of NSIds is to organize the space such that information related to a single digital specimen are close. 

Our job would to be to organize and group information related to a single digital specimen and resolve this to an existing NSId or propose a new one if one does not exist yet. Preston would record all of this grouping, linking or proposing business.

# Previous Notes

Going forward ---
1. Separate the 3 combined logs <-- Jorrit
1. Drop the aggregate figure 1.f <-- Michael
1. Add abandoned URLs to figure 1 <-- Michael
1. Add ratios of link rot / content drift ^^ try to put these in one graph? (left axis absolutes, right axis percentages) <-- Michael -- #1
1. Chop abstract down to 150  words <-- Michael
1. Publish datasets <-- Jorrit
1. Include breakdown of what it means to preserve (3 points courtesy of Dr. Fortes) -- preserve, point, find <-- Michael
1. Add references <-- Jorrit + Michael
1. Add description of hosting / preservation methods <-- Michael
1. Repeat reliability analysis on deeplinker.bio and zenodo archives -- using hashes instead of URLs - just have to run <-- Michael + Jorrit guidance    (preston clone --remotes once or twice, preston verify)
1. Reword title <--
1. Politically sensitive (iDigBio) example  -- maybe a FLMNH dataset
1. (Parking lot) investigate registry/non-occurrence/bio/specimen data content types

Michael will dedicate at least FULL hour of every day

# Previous Notes

FIGURE 1 – cumulative numbers
x-axis is time (of crawl)
y-axis is
- total number of unique urls seen
- total number of unique datasets seen

Make once for 
Repeat for each network

Caption: The number of unique urls and unique contents observed over time a) all observed biodiversity networks, b) GBIF, c) iDigBio, d) BioCASe, e) BHL, f) DataONE.

Fun facts to include somewhere in Results:
    Volume of networks (in bytes)
    Dataset size distribution

TABLE – per network link rot / content drift statistics
    For each network:
    #urls with link rot
    #urls with content drift
    %urls with link rot
    %urls with content drift
    average url uptime (time to live / link stability) + std dev (units of crawls?) Maybe just #resolved/total
    average url duration of steady content (content stability) + std dev
    % distributions of url health indicators – need to formulate and assign health indicators!

oxoxoxoxox
_111111111

oooooxxxxx
_000010000

oxUUUo
_100001

As before, repeat for each network and then do one big aggregation

need to confirm normal distribution
- if plazi migration etc. throw off distributions, maybe find statistics by domain name

FIGURE - bar chart 

Two dimensions for URL health:
    Availability -- Rotten > fresh
    Stability / Activity / Consistency -- Unstable -> stable


# Previous notes

----- Plan for finishing the paper -----
1. Oct 3-15, prepare text and produce figures
 - Trim the abstract to 150 words max (do later) <-- #6/7
 - Methodology <-- #2 -- finalize url health indicators on 2 dimensions
 - Results <-- #3
 - Conclusions <-- #4
 - Discussion <-- #5
 - Sketch figures <-- DONE
 - Process data so it can be made into figures <--- first -- 92% DONE
 - Make 2 figures and a table <--- first
 - Publish data <--- DONE
 - References <-- #6/7
1. Oct 15, collaborative review of full draft
1. Oct 16-18, make suggested edits and prepare for submission

Submission deadline to BioScience and a preprint server - Oct 21 (Monday)


# Previous Notes

# Shopping list
1. systemd timer on preston.acis.ufl.edu -- let's switch to using the .jar
1. zenodo -- just use the latest version
1. HDFS storage

 https://github.com/bio-linker/dwca2parquet - example of using singularity to packages deps into single executable. Nice to package complex things like apache spark. Or perhaps a triple store like apache jena fuseki so can you can do:

preston ls | jena "[sparql]" > result.nq

https://github.com/bio-guoda/guoda-services/issues/79#issuecomment-535568844 - for hdfs discussion 

How much space is on preston.acis.ufl.edu?

https://github.com/bio-guoda/preston/issues/19 - migrating old prov logs to include qualifiedGenerations

preston ls | preston migrate 

generates a log like:

... event is a migration by preston

for each ... generatedBy followed directly by ..hasVersion... (should also mi

insert qualifiedGeneration after creating new generation uuid.

https://github.com/bio-guoda/preston/issues/23 - should install OBIS / ALA observatories in Germany after releasing preston. Sooner gather than later.

https://academic.oup.com/bioscience/pages/General_Instructions#MANUSCRIPT%20PREPARATION - suggest to poll interest for publishing our results with editor in chief. 

Ranked form:


    --> Biologist’s Toolbox articles discuss technology’s contribution to the practice of biology

    --> Forum articles summarize research, but with a more explicit emphasis on conservation, policy, and/or management.

    Professional Biologist discusses issues in the practice of biological professions.

    Overview articles review and synthesize recent advances in important areas of biological research broadly related to the environment.

    Education articles generally present primary research on formal and informal biology education and citizen science, but reviews and syntheses are also welcome. In all cases, submissions should strongly emphasize application.

    Thinking of Biology consists of essays on the philosophy of biology.

    Biology in History articles address the history of biological thought on a general topic of interest to a wide range of biologists.


an example "forum" article published in bioscience:
Tatsuya Amano, James D. L. Lamming, William J. Sutherland, Spatial Gaps in Global Biodiversity Information and the Role of  Citizen Science, BioScience, Volume 66, Issue 5, 01 May 2016, Pages 393–400, https://doi.org/10.1093/biosci/biw022

"[...] Using data stored in the GBIF [...]"

"[...] Although stochasticity and the time lag between data collection and storage may partly explain the declines, these results suggest that scientific efforts to collect and share species occurrence data have at best not improved—and even potentially declined—in some data-poor regions despite spatial information gaps being recognized as a challenge since the 1980s (Western et al. 1989).[...]"

"Biologist's Toolbox" article: focus on meta-research / process 
Kendra Spence Cheruvelil, Patricia A Soranno, Data-Intensive Ecological Research Is Catalyzed by Open Science and Team Science, BioScience, Volume 68, Issue 10, October 2018, Pages 813–822, https://doi.org/10.1093/biosci/biy097


---- EMAIL to editor BEGINS HERE ---

editorinchief@aibs.org
Dear Editor in Chief,
 
We’d like to inquire about whether our research is a good candidate for submission to the BioScience journal. We think this research fits into the Biologist’s Toolbox issue section, but maybe another section is more appropriate. Our running title:

"Linkrot and content drift prevent reproducible research using global biodiversity information systems"

We've monitored major biodiversity data networks (GBIF, BioCASe, iDigBio, etc.) over the course of the past year and found that a significant portion of datasets become unavailable or change over time. Since these information systems do not archive past datasets, but merely act as search indexes, this prevents the retrieval of datasets referenced in past research using customary URLs or DOIs. We believe that ongoing linkrot and content drift are threats to the continuity of our digital scholarly record. We propose an alternate approach to reliably reference and archive datasets.

Please let us know whether this is a topic that would be relevant for your journal, BioScience.

Thank you,
Michael Elliott*, Jorrit Poelen**, and Jose Fortes*

*Advanced Computing and Information Systems Lab at the University of Florida
** Global Biotic Interactions, Oakland, CA

---- EMAIL ENDS HERE ----

# Past notes

Agenda: 

(Michael) look into anomalous crawls
(Icaro) need to try the id generation for names, related to https://github.com/bio-guoda/guoda-services/issues/76
(Icaro) I'd like to talk about duplicates in iDigBio datasets, grouping by hand-selected terms (eventDate, locality, collectedBy, scientificName, ...) review results, and figure out how to deal with "clerical review" or classification of the kind of record duplicates. 
(Icaro) Jose suggested a student (Aditi) queries for fieldNotes / comments / dynamic properties to do natural language processing to discover links etc. How to help query json formatted rows ? Let us work through an example. 
(Jorrit) understand whether there's anything we can do to help make it easier to others (or our futures selves) to get started with our datasets and research questions.
(Michael) give context to current status of NSF report writing

Notes

About Iid generation - 

Icaro - I used jupyter session that uses 5 nodes in the cluster - "5 -PySpark python3" . 

Jorrit - from memory there's an easy to add columns using "withColumn" , sort of like a "map" using some UDF (user defined function). Jorrit does some demoing of the method outcome described in  https://github.com/bio-guoda/guoda-services/issues/76

Michael - about the anomalous crawls - 

Jorrit - crawls under investigation (hash / startedAtTime statement) :

hash://sha256/af0bb2c89571a30815d4488e72dede84a2ffc102bb87961f06884509fd5d1dae  2019-02-04T16:33:24.359Z (

hash://sha256/261177a96185166f1c301beacf7350abff03d1b5710be6bfd8c4aff9caffef12  2019-03-01T20:37:34.877Z

hash://sha256/5a39b7bbe9d1bc46ed2eb7bd76c490b5c85a09369a7cf7dc18fa04532679e9a7 2019-03-31T23:33:18.478Z

one in March (started at 2019-03-01) has
$ preston cat hash://sha256/261177a96185166f1c301beacf7350abff03d1b5710be6bfd8c4aff9caffef12 | wc -l 
99563
lines

while a crawl started in 2019-02-01 has:
$ preston cat hash://sha256/af0bb2c89571a30815d4488e72dede84a2ffc102bb87961f06884509fd5d1dae | wc -l 324802 
lines 

turned out that the March 01 crawl stopped because the gbif api caused an error, preventing the full gbif registry to be traversed (see  "<https://api.gbif.org/v1/dataset?offset=8560&limit=20> <http://purl.org/pav/hasVersion> <https://deeplinker.bio/.well-known/genid/1b9bd20f-42ab-3014-bf0a-dd9af23664be> .")

$ preston cat hash://sha256/261177a96185166f1c301beacf7350abff03d1b5710be6bfd8c4aff9caffef12 | tail <http://danbif.au.dk/ipt/archive.do?r=dictyoptera> <http://purl.org/pav/hasVersion> <hash://sha256/18ace5b1a8fd8c77d37e9f524e57ac443d94f298de933b73ef0c9ba02e37bd52> . <31b9cd20-cea0-4e01-bcef-0693cd81f70d> <http://www.w3.org/ns/prov#hadMember> <http://danbif.au.dk/ipt/eml.do?r=dictyoptera> . <http://danbif.au.dk/ipt/eml.do?r=dictyoptera> <http://purl.org/dc/elements/1.1/format> "application/eml" . <hash://sha256/5288322a57433a02e1d63c75e0602797df1546f1824866fcd3ecf05c6967b621> <http://www.w3.org/ns/prov#generatedAtTime> "2019-03-02T02:07:48.908Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <hash://sha256/5288322a57433a02e1d63c75e0602797df1546f1824866fcd3ecf05c6967b621> <http://www.w3.org/ns/prov#wasGeneratedBy> <93dfc861-dfa3-4556-b50b-0b1c50ea8d49> . <http://danbif.au.dk/ipt/eml.do?r=dictyoptera> <http://purl.org/pav/hasVersion> <hash://sha256/5288322a57433a02e1d63c75e0602797df1546f1824866fcd3ecf05c6967b621> . <https://api.gbif.org/v1/dataset?offset=8560&limit=20> <http://purl.org/dc/elements/1.1/format> "application/json" . <https://deeplinker.bio/.well-known/genid/1b9bd20f-42ab-3014-bf0a-dd9af23664be> <http://www.w3.org/ns/prov#generatedAtTime> "2019-03-02T02:07:52.091Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <https://deeplinker.bio/.well-known/genid/1b9bd20f-42ab-3014-bf0a-dd9af23664be> <http://www.w3.org/ns/prov#wasGeneratedBy> <93dfc861-dfa3-4556-b50b-0b1c50ea8d49> . 

<https://api.gbif.org/v1/dataset?offset=8560&limit=20> <http://purl.org/pav/hasVersion> <https://deeplinker.bio/.well-known/genid/1b9bd20f-42ab-3014-bf0a-dd9af23664be> .


In preston v0.0.9 https://github.com/bio-guoda/preston/tree/0.0.9 , a bug was fixed related to way historic results was retrieved, including. See related commit https://github.com/bio-guoda/preston/commit/6ef18dcfeef7a4699e593dfe00a9a622022f3fb2 



To get a list of provenance logs and associated start times: 

preston history --log tsv | cut -f1 | parallel "preston cat {1} | head -n200 | grep startedAtTime | xargs echo {1} " 

Log preceding Feb crawl (i.e. hash://sha256/af0bb2c89571a30815d4488e72dede84a2ffc102bb87961f06884509fd5d1dae) is:

preston cat hash://sha256/d99fa37caa268f8061980001146ed2a566e814d0740bb1974b76847512be95d3 | wc -l
1768784

preston cat hash://sha256/af0bb2c89571a30815d4488e72dede84a2ffc102bb87961f06884509fd5d1dae | wc -l
324802

The many lines in previous logs were generated due to including all of the version of the previously included url in the current crawl - for instance:

<https://api.gbif.org/v1/dataset> <http://purl.org/dc/terms/description> "Provides a registry of Darwin Core archives, and EML descriptors."@en . <https://api.gbif.org/v1/dataset> <http://purl.org/pav/createdBy> <https://gbif.org> . 

<https://api.gbif.org/v1/dataset> <http://purl.org/dc/elements/1.1/format> "application/json" . <https://api.gbif.org/v1/dataset> <http://purl.org/pav/hasVersion> <hash://sha256/184886cc6ae4490a49a70b6fd9a3e1dfafce433fc8e3d022c89e0b75ea3cda0b> . 

<hash://sha256/1846abf2b9623697cf9b2212e019bc1f6dc4a20da51b3b5629bfb964dc808c02> <http://www.w3.org/ns/prov#generatedAtTime> "2018-09-03T02:19:14.636Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> .
 <hash://sha256/1846abf2b9623697cf9b2212e019bc1f6dc4a20da51b3b5629bfb964dc808c02> <http://purl.org/pav/previousVersion> <hash://sha256/184886cc6ae4490a49a70b6fd9a3e1dfafce433fc8e3d022c89e0b75ea3cda0b> . <hash://sha256/554fdab07f2372bf363a1d7ef30fcf4c32e1da98b95a6342780c5eb35e0e7b38> <http://www.w3.org/ns/prov#generatedAtTime> "2018-09-04T07:10:10.041Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <hash://sha256/554fdab07f2372bf363a1d7ef30fcf4c32e1da98b95a6342780c5eb35e0e7b38> <http://purl.org/pav/previousVersion> <hash://sha256/1846abf2b9623697cf9b2212e019bc1f6dc4a20da51b3b5629bfb964dc808c02> . <hash://sha256/378a488246ce376087af20a614f6a9d8cbe7a9d2441125639a7775d787ffb993> <http://www.w3.org/ns/prov#generatedAtTime> "2018-09-04T20:49:43.017Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <hash://sha256/378a488246ce376087af20a614f6a9d8cbe7a9d2441125639a7775d787ffb993> <http://purl.org/pav/previousVersion> <hash://sha256/554fdab07f2372bf363a1d7ef30fcf4c32e1da98b95a6342780c5eb35e0e7b38> . <hash://sha256/84c02061d5ff18042f7cef767b2799ce2b1f51ecea8d7308b9a4ec1d179d6c5f> <http://www.w3.org/ns/prov#generatedAtTime> "2018-09-05T07:28:54.294Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <hash://sha256/84c02061d5ff18042f7cef767b2799ce2b1f51ecea8d7308b9a4ec1d179d6c5f> <http://purl.org/pav/previousVersion> 
<hash://sha256/378a488246ce376087af20a614f6a9d8cbe7a9d2441125639a7775d787ffb993> .

compare with 
https://github.com/bio-guoda/preston/blob/master/analysis.md#linkrot-and-content-drift-revisited

To investigate the February "new-content" spike:
    - Count the number of new URLs added per crawl
    - Check hadMember statements per crawl for consistency
    - Investigate the diff of a sorted list of URLs

make a list of all urls in various registries - 
$ preston cat hash://sha256/af0bb2c89571a30815d4488e72dede84a2ffc102bb87961f06884509fd5d1dae | grep hadMember | cut -d ' ' -f3 

$ diff tmp/jan_urls tmp/feb_urls | grep '^<' | wc -l
2238
$ diff tmp/jan_urls tmp/feb_urls | grep '^>' | wc -l
4409

march hash://sha256/261177a96185166f1c301beacf7350abff03d1b5710be6bfd8c4aff9caffef12

Total unique member URLs in Jan: 47970 
Total unique member URLs in Feb: 50141


the analysis should include the most recent hash:

currently, that's always the right hand-side (or object) of:

<url> <hasVersion> <hash:sha256/....>

previously, it could be:
<url> <hasVersion> <hashX>

or

<url> <hasVersion> <hashA>
<hashB> <previousVersion> <hashA>
<hashC> <previousVersion> <hashB>

Where hashX and hashC should be considered, respectively. 

iDigBio elastic search API: https://github.com/idigbio/idigbio-search-api/wiki

Related to the iDigBio "data" columns, see an example at https://github.com/iDigBio/idigbio-search-api/wiki/Examples . It appears that all the columns in the original dataset records 

Jorrit - you can use hierarchical schema queries like:

val idigbio = spark.read.parquet("...")

idigbio.select("data.`dwc:fieldNotes`") to select only one of the "data" columns.

Major Activities:

    Developed functioning tracking software that archives and monitors for changes in online public data repositories and logs origination and movement of data

    Tracked a year’s worth of biodiversity data and logged its provenance over time across different biodiversity networks, including GBIF, iDigBio, BioCASe, DataOne, and BHL

    The data sources for each biodiversity network were sampled weekly from September 2018 through February 2019, then sampled monthly thereafter

    As of July 2019, our data observatory has currently collected over 400GB of versioned biodiversity data, maintaining detailed provenance logs that include the origin, date of access, and versions encountered for every observed dataset

    Explored techniques for quantifying similarity of two data records for the purpose of duplicate data record detection

    Explored techniques related to entity resolution across data networks using non-trivial methods, including substring matching using a probabilistic approach and construction of word vector embeddings


Specific Objectives:
This year’s objectives included the following:

    Develop the software infrastructure required to combine and link multiple datasets

    Design methods for discovering relationships across biodiversity data networks

    Process input datasets into a graph of relationships

    The resulting graph will be the subject of a publication and made publicly available for download


Significant Results:

    The data versioning tracked in our data observatory shows that many biodiversity datasets are regularly updated, and that these updates usually only consist of changes in metadata without any change to the actual data, e.g. “last modified date”


Things to add:
    We have time-series data for observatory size, etc. (link above somewhere); can relate change in total data size with number of records/datasets changed and GET SOME NUMBERS.
    Details about Jorrit's presentation - see https://www.globalbioticinteractions.org/2019/07/10/associating-with-natural-history-collections/ and https://osf.io/a2v8g/ . https://doi.org/10.17605/OSF.IO/A2V8G .

-----------


10a EST
Michael, Jorrit

Ways to measure linkrot -

link rot scenarios:

(gracefully retire an url) 1. dataset moves from https://0.example.org to https://1.example.org and neither https://0.example.org and https://1.example.org never caused any linkrot when they was registered. However, after registery update, https://0.example.org was taken down.

(dead link) data set url is no longer producing data

("crappy" link, drifting) data set url is intermittently producing data: broken sometimes

("crappy" link, well-behaved) data set url is intermittently producing data: broken sometimes

("error" links) urls produce error messages instead of expected well-formed content (e.g., biocase xml files are not present, html errors pages instead of gbif json registry files)

(active, drifting link) data set url is actively producing data and the data changes

(active, well-behaved link) data set url is actively producing data and the data doesn't change


well-known.genid

To capture Link Rot cases with Preston:
    1. Gather all the URLs that give the well-known.genid
    2. Gather all known URLs (past and present) and check for the same/changed data

        *Can exclude all URLs that were both queried in the last crawl

    3. Use dataset UUIDs to detect gracefully-retired URLs
    
    Plot rate of change of URLs and content relative to UUIDs (data set UUID can be interpreted as the activity of maintaining / curating a dataset)

   link-rotty-ness ratio: 

    # well-known per url / total versions per url

    # well-known per UUID / total versions per UUID (assuming that each url is associated with a uuid)


   drifty-ness ratio:  (how it changes over time)

    (# distinct number of content hashes per url / total number of times a url was queried) - 1

    (# distinct number of content hashes per UUID / total number of times a UUID was queried) - 1


   UUID live forever-ness:

    ( time crawl started < a time UUID in crawl < time crawl ended ) / # crawls


    time UUID appears first in crawl (UUID born)

    time UUID appears last in crawl (UUID died if last crawl < most recent crawl)

    time UUID appears last in crawl (UUID zombie if it appears intermittently in crawl, not continuously)

    1 - represents a presence, 0 - absence:

    0000111111 (well behaved, average lifespan: )

    001010101 (zombie, average lifespan: 1)

    000111000 (likely dead, average lifespan: 3)

    111110000 (likely dead, average lifespan >=5)

    1111111111 (well behaved)


    URL -> 0000111111

    UUID -> 000111000


    (1) registry content hash <> UUID

    (2) URL <> content hash

    (3) UUID <> URL



# cat prov | grep '#hadMember'
...
f88f9c5b-9097-4bfe-877a-8917b08f75e3        http://www.w3.org/ns/prov#hadMember        http://ipt-inpn.gbif.fr/eml.do?r=IPT-4EC7C296-B18C-7F44-E053-2614A8C0640D
hash://sha256/8ba0b22052985246e977df19c7a45e92b7030eef4d0369ba396ac58dd0aa0c38        http://www.w3.org/ns/prov#hadMember        b0dd9739-9cfa-4ee4-8e17-358c9e6a46f8
b0dd9739-9cfa-4ee4-8e17-358c9e6a46f8        http://www.w3.org/ns/prov#hadMember        http://ipt-inpn.gbif.fr/archive.do?r=IPT-4A9DDA1F-B7F6-3E13-E053-2614A8C02B7C
b0dd9739-9cfa-4ee4-8e17-358c9e6a46f8        http://www.w3.org/ns/prov#hadMember        http://ipt-inpn.gbif.fr/eml.do?r=IPT-4A9DDA1F-B7F6-3E13-E053-2614A8C02B7C
hash://sha256/8ba0b22052985246e977df19c7a45e92b7030eef4d0369ba396ac58dd0aa0c38        http://www.w3.org/ns/prov#hadMember        743071a4-0900-4f6a-8571-28ff62a1d9fa
743071a4-0900-4f6a-8571-28ff62a1d9fa        http://www.w3.org/ns/prov#hadMember        http://ipt-inpn.gbif.fr/archive.do?r=IPT-4A9DDA1F-B849-3E13-E053-2614A8C02B7C
...


BioCASe host ~ "bgbm.org"

BioCASe registry files should look something like:
https://github.com/bio-guoda/preston/blob/57e0dd4ee0b089fd0860ba373fdd1c2b87ce6b57/src/test/resources/bio/guoda/preston/process/biocase-datasets.xml#L17

look for mimetype
"application/abcda"

for the BioCASe registry crawler, see:
https://github.com/bio-guoda/preston/blob/57e0dd4ee0b089fd0860ba373fdd1c2b87ce6b57/src/main/java/bio/guoda/preston/process/RegistryReaderBioCASE.java#L41


# preston get hash://sha256/7a5575f996abd8c5028533f8edbc41b14ecf5ba3ed202551bef64455fa6990b4 --remote http://preston.acis.ufl.edu | less
Cant create datasource GFBio_eXist-db. No PSF can be found!


Shopping list for the paper
3. Add BioCASe relationships to provenance log (https://github.com/bio-guoda/preston/issues/14)
6. Create a time series life history of URLs using the 01s format above (find whether URLs produce content and when)
4. Find .wellknown/genids
5. Plot rate of change of URLs and content relative to UUIDs
1. Propose abstract for review
2. Paper title




## Worksession 8 July 2019

1p EST
Michael, Icaro, Jorrit

goals:
1. better understand how to monitor mesos jobs
2. abstract and outline of "link rot and content drift" paper
3. go over recent refresh of analysis of content drift / observatory size
4. figure out how to best document ACIS infrastructure figures / shared understanding (re: discussion with Ron)

notes:

1. how to monitor mesos jobs / what the jobs do? We looked at:
https://github.com/bio-guoda/preston-scripts/blob/master/spark-job-dwca2parquet.json
and associated spark program:
https://github.com/bio-guoda/idigbio-spark/
and mesos job monitor at:
https://mesos02.acis.ufl.edu:5050/
and associated spark job web UI via:
mesos -> framework -> web UI (https//somehost:4040/)

2. how to get just the provenance files on my hard disk

Just run:
preston log --remote http://preston.acis.ufl.edu 
preston ls --remote http://preston.acis.ufl.edu

that gets the index files along with the provenance files. 

e.g.,
1. mkdir preston-prov dir
2. cd preston-prov
3. run preston log --remote http://preston.acis.ufl.edu
4. to download prov + index files into local data folder. 
5. to check you can run: ```preston log``` (without the remote) or do ```preston history```
6. check the remote history ```preston history --remote http://preston.acis.ufl.edu

Ways to incrementally publish preston archives:

1. first version: (endpoint zenodo.org/4444/files/ )

    1. root index file

    2. index file 

    3. prov file 

    4. 256 tar balls preston-aa.tar.gz preston-a0.tar ...

2. first version: (endpoint zenodo.org/12345/files/ )

    1. root index file

    2. index file 

    3. prov file 

    4. 256 tar balls preston-aa.tar.gz preston-a0.tar ... (only including new files)


rebuilding using preston:

preston history --remote https://zenodo.org/4444/files/,https://zenodo.org/12345/files/

e.g., 
https://zenodo.org/record/3251134 (bhl archive on zenodo)
https://archive.org/details/preston-bhl (bhl archive on internet archive)

preston package --size 50GB 

    --> 


Would it be an idea to compare the characteristics of BHL and DataONE networks with GBIF/iDigBio/BioCASe networks?

$ preston history --log tsv | cut -f1 | tail -n1 | xargs preston get | more 
BHL started monitoring mid-May 2019 
DataONE started monitoring mid-Oct 2019

$ preston history --log tsv | cut -f3 | xargs preston get | grep startedAtTime <b6a73da4-25f4-4829-bc0f-886f65b7e496> <http://www.w3.org/ns/prov#startedAtTime> "2018-10-17T22:42:41.609Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <b6a73da4-25f4-4829-bc0f-886f65b7e496> <http://www.w3.org/ns/prov#startedAtTime> "2018-10-17T22:42:41.609Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <044dea8b-0169-4751-9f61-82f53aa2dbbf> <http://www.w3.org/ns/prov#startedAtTime> "2018-11-13T15:13:01.286Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <b34ce2a0-ec51-4fd5-a67a-990d6c08bca5> <http://www.w3.org/ns/prov#startedAtTime> "2018-12-04T01:25:48.721Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <7fe26593-d48d-4c4c-93f2-79885231e36f> <http://www.w3.org/ns/prov#startedAtTime> "2019-02-08T00:17:15.510Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <a0c36b74-4c95-4a7d-9cf1-994b3bc16961> <http://www.w3.org/ns/prov#startedAtTime> "2019-02-13T08:55:08.176Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <fd271e0a-ed05-4805-81ae-7ad6dba9b52a> <http://www.w3.org/ns/prov#startedAtTime> "2019-03-13T07:55:12.903Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <7415c514-572d-4b26-8a95-1133cc77a194> <http://www.w3.org/ns/prov#startedAtTime> "2019-04-29T19:11:30.720Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <d75927b3-8a33-45ed-8e02-bcc35b52b67c> <http://www.w3.org/ns/prov#startedAtTime> "2019-05-14T20:26:29.383Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . <3b294f86-9437-4bda-a4a4-15d3cdda2f58> <http://www.w3.org/ns/prov#startedAtTime> "2019-06-01T07:32:31.022Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> .

What are the metrics to determine whether an archive is well-behaved?

link rot and content drift 

archive is well-behaved if linkrot == 0 and content drift == 0 

Content drift metric? How to measure content drift? 

urls, bytes, time. 

linkrot
prov hash, url, data hash, time, is blank?
prov hash1, https://example.org/archive.zip, data hash 1 , 2019-01-01, no
prov hash2, https://example.org/archive.zip, N/A, 2019-02-01, yes

content drift:
prov hash1, https://example.org/archive.zip, data hash 1 , 2019-01-01, no
prov hash2, https://example.org/archive.zip, data hash 2, 2019-02-01,  no

where (data hash 1) <> (data hash 2) and (prov hash1) <> (prov hash2)

what if two urls share the same content/data hash? 

How is content drift related to the consistency of data produced by network (i.e. collection of URLs) or by an individual URL? 

Content drift is a measure for the consistency of data. 

Unit of content drift?

change / URL / second

quickly drifting URLs
slowely drifting URLs

change = binary? yes/no. If we only have hashes, then change is binary. Measure of distinance is binary. 0 or 1. trinary: -1, 0, 1 , where -1 indicates blank data, 0 means no change, and 1 means present and changed. More advanced method could include domain dependent data (e.g., does sorting matter? last updated timestamp relevant?).

If a archive is well-behaved in the trinary sense, you can save a shit ton of money without losing reproducibility. You can still measure non-trinary well-behaved. 

the method of measure change determines whether an archive is well-behaved. 

Should we use one or more methods to determine changes? 

what is the purpose of a URL? To temporarily access the data.

longevity of a data < 1 mo for a rotten data url . 

2 different kinds of urls: registry urls, data urls. registry urls point to registry files that contain data urls. 

E.g., 
GBIF has an dataset API 
Preston archives all of the GBIF dataset API results
Preston collects dwca urls from the GBIF dataset API 

What if the registry no longer contains dataset urls? Is that link rot? Preston does currently *not* revisit urls that are no longer provided by the registry. 

On any kind of data download error, "dereferencing of a url", Preston generates a unique skolemized blank node. For example of blank nodes, see https://github.com/bio-guoda/preston#data-access-monitor . 

Anything that matches - grep "/.well-known/genid/" is a blank node. 

Link rot metrics - 
absolute: # rotten dataset urls 
relative: # rotten dataset urls / total data urls 

list of figures:

1. link rot (absence of data) in time across different networks (GBIF / iDigBio / BioCASe / BHL / DataONE)
2. content drift (change of data produced by URL) in time across different networks (GBIF / iDigBio / BioCASe / BHL / DataONE)
3. volume in bytes (hard disk) in time across different network
4. (optional) retention / overlap (how many URLs produce the same data?) within and across all networks. 

   |
   |                            x
^ |                    x
|  |           x
r |      x
o | x
t__________________________ drift
 time --> 

The figures guide our investigations in mechanisms driving the dynamics. Explain the trends of the graphs in the text. This helps to provide recommendations. 

relative is important to get of proportion, absolute number is important to get a sense of scale.



https://github.com/bio-guoda/preston#data-access-monitor
preston ls -l tsv | grep "/.well-known/genid/" | head
preston ls -l tsv | grep "/.well-known/genid/" | tr '\t' '\n' | grep "/.well-known/genid/" | sort | uniq | head





## Worksession 20 June 2019 

Icaro, Michael, Jorrit

goals:
1. advice on setting up a Preston observatory / remote
2.  many questions to be answered

Notes - 

Jorrit - went to a workshop in Champaign, IL and worked in detecting identification keys in BHL https://github.com/bhl-gn-workshop/Identification-Key-Finder

Michael - network bottlenecks are slowing down access to preston archives. (e.g., network access to server in Germany are cause of bottleneck).

Icaro - ACIS server room may have unused hardware we can use for our own experiments

Jorrit - as we are trying to setup a preston data archive / https://github.com/bio-guoda/preston#docker to run preston in container

Jorrit - for configuration on how preston images are built - https://github.com/bio-guoda/preston/blob/master/pom.xml#L140 / notice the "update" default argument

Jorrit - 
```shell
# 

Jorrit - find data.preston.  | head 

```

Jorrit - /00/00/00/00001231342435/data -->  /00/00/00001231342435

Michael - created issue https://github.com/bio-guoda/preston/issues/11. Michael or Andrew will fix it.

Jorrit - script to migrate old preston folder structure to new one:

sed -e "s+/data++g" | sed -e "s+.*/++g" | awk '{ print substr($1,1,2) "/" substr($1,3,2) "/" $1 }' 

```shell
$ echo "31/85/8b/31858b0c840ec76d23b7de2b4b0ce8339957f9cdd925f236861f26ae6b35eff9/data" | sed -e "s+/data++g" | sed -e "s+.*/++g" | awk '{ print substr($1,1,2) "/" substr($1,3,2) "/" $1 }' 31/85/31858b0c840ec76d23b7de2b4b0ce8339957f9cdd925f236861f26ae6b35eff9 
```

find . -type f | pv -l > list.txt
cat list.txt | sed -e "s+/data++g" | sed -e "s+.*/++g" | awk '{ print substr($1,1,2) "/" substr($1,3,2) "/" $1 }'
paste list.txt migrated.txt | xargs -L1 mv

Everyone - how do we get our files from preston.acis.ufl.edu into HDFS?

Jorrit - file system is NFS - can we map this to the jupyter server?


---- Email to send to Ron ----

Hi Ron!

I've attached Jorrit and Icaro here.

In the preston.acis.ufl.edu node, there is a NFS drive storage10-10gnfs.acis.ufl.edu:/data/preston.acis.ufl.edu_data where we are currently running our Preston tool.
Do you know where that drive is physically located? Can we logically attach it to other machines?

What is the best setup to pull in the Preston data? Right now we are trying to rsync to an existing server. What is the most efficient way to get that local data into HDFS? What would be a good strategy to expose data using a webserver? The mapping would be, for example,

/mnt/preston.acis.ufl.edu_data/data.preston.acis.ufl.edu/4e/d6/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74
can map one of these formats:
https://preston.acis.ufl.edu/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74

And how should we go about getting a signed SSL certificate for preston.acis.ufl.edu? Can we use letsencrypt.org?

Thanks,
Michael

---- END OF EMAIL ----

Other possible formats:
https://preston.acis.ufl.edu/4e/d6/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74
or
https://preston.acis.ufl.edu/hash://sha256/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74
 

## Worksession 14 June 2019 

goals:
1. identify status / data practices for /guoda/data 
2. (jorrit) get feedback on preston remotes concepts
3. (jorrit) get feedback on preston-scripts (monitoring / data transformation) . (icaro) Q&A on the same.
4. (Michael) go through / review scripts line-by-line 
5. (jorrit, nice to have) show configuration of https://deeplinker.bio (aka https://preston.guoda.bio). 
1. (Michael) explain dwca2parquet (please)



Previous Notes - notes:

Michael and Icaro are working on setting up a virtual machine to locally host Preston data . (a future https://preston.acis.ufl.edu ?)

Icaro - not quite sure what all the parameters in the preston2hdfs.sh mean. Suggest highlight which parameters are likely to change and help user somehow. 
Jorrit - likely to change are source and target preston2hdfs.sh . Suggests to use getopts.
Icaro - I have images for run through, where to put the images. 
Jorrit - See https://github.com/bio-guoda/preston/blob/master/README.md for example on how to include images in markdown. 
Jorrit - supported spark version in cluster is 2.2.0 - any 2.x should probably be sufficient for connecting to acis spark cluster.

action items:

Michael - extend the expected results in the README of preston-scripts to include things like expected hashes, hdfs -cat etc.
Jorrit - move idigbio-spark lib out of s3 into "free" zone
Jorrit - sent scripts to Icaro to start synchronizing preston observatories
Icaro - setup webserver and make it accessible through preston.acis.ufl.edu or similar



## Worksession 6 June 2019 

Icaro, Michael, Jorrit

Michael - to add example of 3 duplicate records in https://github.com/bio-linker/organization/wiki/Duplicate-Detection-Definitions 

Icaro - how to find those duplicate records?

Jorrit - data/

1. brute force find record by [some id] - 
find . -type f | parallel zipgrep [some id] {1}

2. find data portal and only look at archives produced from there (brute force + limit search)

    figure out which ipt / portal the data is coming from / ser

    query the preston dataset graph and get a list of archive hashes

    for each archive hash do 1. 


3. tranform all preston data into parquet files, then use spark to query for some identifiers

4. transform all the preston data in to bz2 text files (expanding zips to bz2 compressed text files), use spark to brute force scan the lines


Shoppinglist of find the source of the three records discussed in 04 June 2019 meeting . 

1. get a list of identifying information for the records -

a) http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724

    Occurrence ID (GUID): 19e6558f-929c-4971-802a-6da90f1dd429  Record Id: 19e6558f-929c-4971-802a-6da90f1dd429

    iDigBio: https://www.idigbio.org/portal/records/a41c5580-1208-48da-8c78-f20df02993d7

b) http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287

    Occurrence ID (GUID): 49780732-3411-45d0-9f61-25e87e4bef57 Record Id: 49780732-3411-45d0-9f61-25e87e4bef57

c) http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7254368

    Occurrence ID (GUID): 2af423e3-24c7-430b-b8cb-cb245dfb3db6 Record Id: 2af423e3-24c7-430b-b8cb-cb245dfb3db6


2. get all the archives / or the relevant archives
3. scan through the (relevant) archives using the identifying information



----- getting preston crawl history 

// getting history tree from a remote
preston history --remote https://deeplinker.bio/ 

// getting the provenance logs from a remote
preston ls --remote https://deeplinker.bio/ 

// get last 6 logs 
preston history -l tsv | tail -n6 | cut -f1 | parallel preston get {1} --remote https://deeplinker.bio/ | grep seinet | head -n1

expected:
<a9dfa037-425b-442b-8974-94487c29114e> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/webservices/dwc/rss.xml> . <http://swbiodiversity.org/seinet/webservices/dwc/rss.xml> <http://purl.org/dc/elements/1.1/format> "application/rss+xml" . 

preston history -l tsv | tail -n6 | cut -f1 | parallel  preston get {1} | grep seinet | sort | uniq > candidates.nq

cat candidates.nq | head -n2 

expected:
<0a253541-84bc-434c-b550-0a1b00856be2> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/content/dwca/NPS-BAND_DwC-A.eml> . 
<0a253541-84bc-434c-b550-0a1b00856be2> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/content/dwca/NPS-BAND_DwC-A.zip> . 

// get a list of all the lines in the provenance logs that include both seinet and ASC 
preston history -l tsv | tail -n6 | cut -f1 | parallel preston get {1} | grep seinet | grep ASC | head -n2 

expected:
<17a53c97-835b-409e-8a9a-c9a7307a4965> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/content/dwca/ASC_DwC-A.eml> . <http://swbiodiversity.org/seinet/content/dwca/ASC_DwC-A.eml> <http://purl.org/dc/elements/1.1/format> "application/eml" . 

// get an EML file related to 
preston get hash://sha256/c98e358170614f23110b5a7d8c51edabb3baae71976a5ed11a5fef4ec980266c --remote https://deeplinker.bio/ 

expected: 
<?xml version="1.0" encoding="UTF-8"?>
<eml:eml xmlns:eml="eml://ecoinformatics.org/eml-2.1.1" xmlns:dc="http://purl.org/dc/terms/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="eml://ecoinformatics.org/eml-2.1.1 http://rs.gbif.org/schema/eml-gbif-profile/1.0.1/eml.xsd" packageId="3bfb6f5f-17e1-4e5d-a3a0-ae2854d3312a" system="http://symbiota.org"
...

preston get hash://sha256/7ff3ae510ca80b6f6b82a52e097f220c64f1f02638d9d8c48c35a174d1c6cdcb --remote https://deeplinker.bio/ > output.zip

zipgrep "19e6558f-929c-4971-802a-6da90f1dd429" output.zip

expected:
Record Id: 19e6558f-929c-4971-802a-6da90f1dd429

7862724,ASC,,,17a53c97-835b-409e-8a9a-c9a7307a4965,PreservedSpecimen,19e6558f-929c-4971-802a-6da90f1dd429,ASC00110062,,Plantae,Magnoliophyta,,Poales,Cyperaceae,"Carex scoparia",1013,"Schkuhr ex Willd.",Carex,scoparia,,,,,,,,cf,,"G. Rink; J. Ledbetter",13300,2015-07-01,,,,,,,,,,,,,"Pinus ponderosa",,,,,,,USA,Arizona,"Coconino County",,"St. Joe Spring north of Forest Lake Estates",,34.34689,-110.79383,WGS84,,,,,,,,2292,,,,,,,,mkw85,"2015-10-28 18:47:13",http://creativecommons.org/licenses/by/3.0/,"Deaver Herbarium",,urn:uuid:19e6558f-929c-4971-802a-6da90f1dd429,http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724

find data -type f | parallel zipgrep 19e6558f-929c-4971-802a-6da90f1dd429 {1} 

Pro tip - 
  grep ".*" output.zip
  
hash://sha256/afcbdf53bb047dcd4cbdf7fc6473814cd58061c346339d9af0bb0fcdf3cda73a
Record Id: 49780732-3411-45d0-9f61-25e87e4bef57

13184287,MNA,,,5418318a-215b-43a2-bbd5-6376f28033fe,PreservedSpecimen,49780732-3411-45d0-9f61-25e87e4bef57,B.38828,,Plantae,Magnoliophyta,,Poales,Cyperaceae,"Carex scoparia",1013,"Schkuhr ex Willd.",Carex,scoparia,,,,,,,,cf,,"G. Rink; J. Ledbetter",13300,2015-07-01,,,,,,,,,,,,,"Pinus ponderosa",flowering,,,,,,USA,Arizona,"Coconino County",,"St. Joe Spring north of Forest Lake Estates",,34.34689,-110.79383,WGS84,,,,,,,,2292,,,,,,,,ko226,"2017-02-23 12:55:29",http://creativecommons.org/licenses/by-nc/3.0/,,,urn:uuid:49780732-3411-45d0-9f61-25e87e4bef57,http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287

using the same method . . . we found: 

preston get hash://sha256/afcbdf53bb047dcd4cbdf7fc6473814cd58061c346339d9af0bb0fcdf3cda73a --remote https://deeplinker.bio/ > output2.zip

zipgrep "49780732-3411-45d0-9f61-25e87e4bef57" output2.zip

Record Id: 49780732-3411-45d0-9f61-25e87e4bef57
occurrences.csv:13184287,MNA,,,5418318a-215b-43a2-bbd5-6376f28033fe,PreservedSpecimen,49780732-3411-45d0-9f61-25e87e4bef57,B.38828,,Plantae,Magnoliophyta,,Poales,Cyperaceae,"Carex scoparia",1013,"Schkuhr ex Willd.",Carex,scoparia,,,,,,,,cf,,"G. Rink; J. Ledbetter",13300,2015-07-01,,,,,,,,,,,,,"Pinus ponderosa",flowering,,,,,,USA,Arizona,"Coconino County",,"St. Joe Spring north of Forest Lake Estates",,34.34689,-110.79383,WGS84,,,,,,,,2292,,,,,,,,ko226,"2017-02-23 12:55:29",http://creativecommons.org/licenses/by-nc/3.0/,,,urn:uuid:49780732-3411-45d0-9f61-25e87e4bef57,http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287


1. Icaro - develop a method to detect duplicates automatically by grouping records using a combination of fields like: collectionDate, scientificName, accessionId  or catalogNumber (?). Trail-and-error or exploratory approach / From there, we can refine. 

2. Michael - Another example of duplicates that shared collection data, and scientific name, but not same occurrence. If the catalog 
  Michael confused catalog number with collector number 

3. Jorrit - how to measure to accuracy / precision of the duplicate detection / linking algorithm? 

4. Icaro - that depends on the definition of a duplicate or a link. 

5. Jorrit - 

6. Icaro - We'd need to extract the candidates, then the human would decide yes/no on duplicates (= detection of false positives) 

7. Michael - build a test dataset

8. Icaro - statistically select random candidates from a set of records that are somewhat similar. Derived quality metrics from that.

next steps:
 
UFL should get access to all data. 
We need a way to convert dwca into flat files. (Jorrit to share prior work on this)
Start doing data experiment 

I am sorry, my machine lost connection (I do not know why).
