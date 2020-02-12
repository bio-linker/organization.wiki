previous notes https://github.com/bio-linker/organization/wiki/2020-01-23-Call-Notes 

## Date / Time 
05 Feb 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Michael

 ## Agenda  
1. previous action items 
1. Select journal to resubmit to 
1. discuss how to use Open Science Framework (see https://osf.io/ck275/ )
1. Connect NSid / Digital Specimen Object to our research questions
1. Plan communications around "Toward Reliable Biodiversity Dataset References" (e.g., see https://discourse.gbif.org/t/toward-reliable-biodiversity-dataset-references/1637/4 )
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing)
1. Discuss follow-up grant opportunities
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio )

## Action Items
1. (Michael) - resubmit paper to Ecological Informatics 
1. (Jose, Michael, ongoing) - implement OSF-based communication for meeting notes, papers etc.  "everything" related to our interactions.
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digtal specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Michael, done) consider adding clarification to Elliott2020 paper for what is being hashed. 

## Note 

Michael - no clarification needed to describe what is being hash in Elliott2020 paper. 

Michael - resubmission: would like to add highlights first, then resubmit. 

Michael - I'd like to review the highlights now:


1. Location-based identifiers such as URLs and DOIs do not reliably reference digital biodiversity datasets.
2. Between 13%-73% of digital biodiversity datasets in major biodiversity data networks GBIF, iDigBio, DataONE, and BHL changed or were unavailable in period March- October 2019.
3. Cryptographic content-based identifiers provide a reliable method to reference biodiversity datasets.
4. Dataset observatories using content-based identifiers were implemented to monitor existing networks and facilitate decentralized archival and reliable distribution of biodiversity datasets.

Jose - shorten last line, otherwise ok.

Jose - OSF FAQs - you can export all the content. Using OSF to avoiding lock-in. 

Jose - suggests to add paper to OSF and keep papers private when needed

Jorrit - parasite collections often borrow host specimens from other institutions. In the parasite collections there are specimens that were extracted fro the host specimen, which was later returned to owning institution. Parasite record describes host in/on which it was found; sometimes references to an occurrence ID in another collection. When integrating, need to first register other specimens to be able to make links. Example: if museum A has parasite and museum B has host, A might only contain a reference to the host in B, but B contains all the useful information. Must first index all records in B before making a link from parasite in A to host in B. NSId could be used to make the link more explicit. Currently, host references might point to a specimen in an unindexed repository or be ambiguous.

Jorrit - different information systems (e.g. GloBI) could have specific indexes of NSId <-> related specimen data.

Jorrit - went thorugh exercise with U. Mich to resolve 3 example host references. One was nicely referenced (only needed 1 identifier). For other two, needed to make some inferences: needed institution code, catalogue number, and taxonomic name to find one candidate record.

Jose - like triplets that are currently used. Relevant url https://dwc.tdwg.org/rdf/

Jorrit - identifier doesn't have to be one thing that is centrally managed, but could be a list of potentially uniquely identifying information that when grouped could be used to uniquely identify a specimen

Jorrit - I'm interested in finding ways to select those pieces of likely identifying information. I'd be interested in seeing if such an algorithm would find the same things that match our intuition, e.g. occurrence IDs

Jorrit - I've been able to identify broken references e.g. in Arctos and give/get feedback

Jose - what's the relationshiop between our discussions of trying to uniquely identify records and the NSId paper

Jorrit - to tie directly with NSId; have a method that takes existing collections and retroactively assign an NSId to them. If we have a workflow to say "this is one physical specimen" then we can make lists of identifying information and link records with datasets

Jorrit - connection with parasite-host example: that is a use case where you explicitly need linking identifiers; need a reliable method to identify a parasite record and identify a host record. If we come up with a mostly reliable way to do this at scale, we can retroactively assign NSIds to individual parasite records that we've found and the individual host records that we've found, that both point to their associated physical specimen. Like introducing house numbers to existing homes (house + sheds + pools + garages + etc). We find a way to point to a specimen. Then we can assign an NSId to it.

Jose - because we're working with parasite + host, in order to link these two to facilitate quick discovery, information retreival, etc. we need NSId. This proves that NSId is a good idea. But what is the connection with what we have done?

Jorrit - the reason we did what we did (all the preston work) was to be able to have a way to version the data that we work with. It's an issue, the fact that we can't identify distinct digital specimens in our collected data. This goes back to the original intent of the EAGER grant-  to study how identifiers are used in the datasets to link associated data. We're jumping from collecting/identifying/describing datasets, to looking at the data within them.

Jose - in what sense are we revisiting what we did in this context?

Jorrit - we can apply the techniques we've used to version and capture the process of acquiring digital datasets to describe the kinds of information that we use to identify specific physical specimens.

Jorrit - suppose we have an algorithm to identify all the digital specimens that we have data for. Based on "this" information, I can identify these records as describing the same physical specimen. I need a place to store this information. Our methods in the previous paper help us to write that down in an explicit way: the provenance of the process of grouping digital information that points to one physical specimen.

Jose - we're interestied in versioning specimen objects; we're capturing anything that might have changed about the specimen object as well as the actions done to construct that digital object. Could include metadata about the object, the links that connect it to other things, the process that led to the construction of the links themselves. Question: these links that connect to other things; if they are not themselves versioned, then the versioning of the object identifier needs to reflect changes in the data that is pointed to by the links. But you may not have control over that link?

Jorrit - an inferred link?

Jose - if you insert a link into the specimen record (e.g. weather data) it might not be versioned. Link might have analogous link rot/content drift issues as URLs.

Jorrit - you can describe what you see, in a reliable way. You can also convey the links/information you find in a very reliable way. All of this information itself can be versioned, and it's useful to do so.

Jose - could introduce a definition of a reliable specimen object as one where all the objects that are internally referenced are themselves reliable. If one of those objects is not reliable, how could the specimen object be made reliable? How can we make something reliable out of unreliable components?

Jorrit - going back to parasites example some records might be considered unreliable because host cannot be found. If you somehow resolve the link to the host, then the parasite record becomes a little more reliable.

Jose - maybe we could say "it becomes reliable at that time" ... until things change again.

Jorrit - "at that time" i.e. "with this version"

Jose - could posulate certain properties, then propose what it takes to make a digital specimen object a reliably referencable object. And if one of these properties is not valid, what can we do to account for that?

<Jose leaves>

Jorrit - let's exercise our skills to write it down. In current example collections (Jorrit has), occurrence IDs should link perfectly. A Zhang et al. paper where we already know the good property to look at, so there's no need to guess it with some algorithm, and the dataset is small enough to do brute force searches (avoiding all the divfficult things related to dirty data), so we can focus on just trying tow rite it down in a provenance log. "We got this record from this dataset and we notice that this link is the same as another record in another dataset, therefore we claim that they are linked". Then you have a provenance log for the claim. The claim itself has  a hash/UUID. A UI might take the proposed claims and let users review/verify them, or assign specific information to that claim. This gives us a framework for a workflow in which we have an algorithm that proposes a link and a way to have a clerical review (aka expert opinion) and have a way to record that in a reliable way.

Jorrit - you can look them up yourself; they're indexed! Here's an example: https://www.globalbioticinteractions.org/?accordingTo=globi%3Aglobalbioticinteractions%2Fvertnet&interactionType=ecologicallyRelatedTo

Jorrit - for training purposes, we could remove information from labeled example set and see if we can still make the links.

Jorrit - if Michael can file the bug, Jorrit can try to fix it, then we can use it to find a specific record and the associated links

Michael - to describe the process of linking two records http://arctos.database.museum/guid/MVZ:Mamm:225311 and http://arctos.database.museum/guid/MSB:Para:27058 using ProvO and PAV: (parsing process) data X has member with occurrenceId Y, this same member has associatedOccurrences "(parasite of) ....", from associated occurenced, (parsing process) link Z was extraced; dataset A has member with occurrenceId Z, (link process = Michael Elliott HumanAgent grad student at University of Florida) B claims that occurrenceId Z is associated with occurrenceId Y because of  "(parasite of) ...." . (log as an issue?) Preston should support describing link processes. Or write a little program that links stuff. (triples/nquads) : input nquads: a version of a rss feed. output: description of parse and link process:

Jorrit : processing pipeline:

step 1.
echo "<https://vertnet.org/rss.xml> hasVersion <hash://sha256/....> ." | linker associatedOccurrences http://arctos.database.museum/guid/MVZ:Mamm:225311  http://arctos.database.museum/guid/MSB:Para:27058  | preston process

step 2.
link all associatedOccurrences

echo "<https://vertnet.org/rss.xml> hasVersion <hash://sha256/....> ." | linker associatedOccurrences  | preston process

preston ls | linker | preston process




## Previous Notes

Jose - about selecting journal - Data Science Journal / Ecological Informatics / IEEE transactions on knowledge and data engineering / ACM equivalent  . Last two IEEE/ASM are "most prestigious" and more technical. Leaving Data Science Journal / Ecological Informatics. Data Science Journal scope is appropriate ~ I have concern about persistence of the journal , not affiliated by a professional society or other ecosystem. Ecological Informatics is not as good of a match, but not mismatch either. If we aim to reach data science and biodiversity informatics folks, the journal might be a good fit.

Jorrit - how about open-access?

Jose - most journal are moving towards open access papers. My main concern is persistence. We want to make sure that the paper can be found 20 years from now. I have experience with losing articles because papers were lost in a migration of platforms. 

Jorrit - do we have budget to publish an open access paper? 

Jose - I am ok with paper being open access.

Jose - decision: Ecological Informatics

Jorrit - we could consider a another paper with technical details for submission to IEEE / ACM journals.

Jose - ACM transactions on data science has yet to publish a first issue, so IEEE might be more appropriate.

Michael - about OSF and relation to our EAGER . The current page at https://osf.io/ck275/ is a landing page that connects all the different links related to the project. 

Jorrit - question to Michael - (1) can you have a local copy of the OSF project and edit offline (2) how do you move data out of OSF ? 

Jorrit - open question where do we keep copies of our meeting notes?

Jose - OSF is good for collaborative writing papers

Michael - I'd like to see how OSF syncs with GitHub wikis. 

Michael - we talked about how NSId / Digital Specimen Object - created a narrative of how it would a work and what it would require . Jorrit shared a use case that may apply - as part of the NSF https://parasitetracker.org  University of Michigan Museum of Zoology that works with Parasite-host records: Parasite specimen needs to be linked to associated the host specimen. A NSid could be used in the linking process instead of the loosely formatted identifers based on institutionCode / catalogNumber / collection date  used today. That's one use case for NSid. 

Jose - there's another TCN that looked at this: Tri-trophic . 

Jorrit - GloBI is integrated with tri-trophic TCN.

Jose - how about the semantics around digital specimen object. intepretation: (1) data directly associated, contains physically, with the digital specimen object or (2) data more loosely associated with digital specimen object.  If we want to link the id to what the object represents or what the object contains. Difference between taking the hash of the object contents, vs taking the hash of the relationship of the objects. 

Jorrit - the NSId is just an identifier that provides a curated link to a physical specimen. This link is curated by an organization that has registered with the global consortium that redirects NSIds to their appropriate internet location that is baked into the NSId. Just like DOIs. When a user queries the consoritum for the DOI/NSId, the request is redirected to the registrant who manages the requested ID. The digital specimen object is hinted to in the NSId. The organization that curates the metadata is able to give the consortium some metadata attached to the NSId. Digital specimen includes: 1) NSId, 2) list of links that point out to related things.

Jose - My understanding -- there is one authority (aka consortium above) that creates the NSIds but does not necessarily own the NSId. Don't yet know who that authority is. When constructing scenario, think of authority and member organizations as different entities.

Jorrit - the only thing the authority knows about is their member organizations; each publisher does not necessarily have to register their ID with the consortium

Jorrit - NSId is meant to be associated with a physical specimen.

Jose - it *could* be associated with a physical specimen. There's discussion over whether they can reference one, two, etc. specimens

Jorrit - could apply the same scheme used in Preston to NSIds. Imagine publisher registers with authority and begins registering specimens with NSIds, sets up redirects that resolve NSIds to 

Jorrit - have a versioned graph of digital specimen objects and their associated NSIds. Now have a way to observe changes in data linked to NSIds and to find those data. The digital specimen object is the list provided by whoever bothers to make it, it starts with some identifying information and ends with a link to associated things. Those links can be followed to find second-order information -- e.g. an associated catalog number is linked to some genetic information that is not directly linked to the NSId in question

Jorrit - regarding our research: we would like to be able to take the inverse approach -- we have a big collection of data that we know contains digital specimen objects. We could look at grouping that data such that each group likely represents one specimen. Those groups can then be identified as digital specimen objects and can be assigned NSIds. Can register with NSId authority to use Preston/etc to automatically make those groupings and associate with NSIds.

Jorrit - groupings of data elements that are associated with one specimen. A DWCA occurrence record is one such natural grouping. There are many different versions of these rows scattered around the dataverse. We will have to come up with a way to take these rows in datasets and put them into groups. Also, the linkages in these rows to other data elements need to be resolved. "Horizontal" associations across different kinds of data associated with specimens, "vertical" associations across different digital object specimens.

Jose - suggest moving forward - Preston - 

Jorrit - Digital specimen is whatever is returned when an NSId is resolved. Preston can give hints about what data is (assign MIME type, etc to each hash)

Jose - suggest to frame the embodiment of NSid - then look into how Preston and content-based idneitification could play a role. Could make visualizations for 1) the registration process for an NSId and for 2) the monitoring process for capturing data associated with an NSId

Jose - try to make whatever we propose agnostic to our solutions/mechanisms

Jorrit - might as well make an abstract as well for the paper that would follow.

Jose - delay preprint sharing for another week to allow for a narrive around how NSId connects to the "Towards Reliable Biodiversity Dataset Reference" 

Jorrit - a web app with a simple UI where you plug in, e.g., a dataset ID assigned by GBIF, then search versions of the dataset ID to generate a list (including download links) for all versions captured by Preston. This would help to present our work to folks who don't enjoy command-line interfaces

## Previous Notes

Jose - to Jorrit: you are trending on twitter. 

Jose - I prefer using OSF for note taking . Specifically for versions of papers. 

Jorrit - happy to experiment with OSF as communication platform. Will take the lead from Jose/Michael . Default is to keep going with existing method.

Jose - to confirm that our regular meeting time is Wed 14:00 EST .

Jose - sent a call for input for a non-technical requirements https://www.federalregister.gov/documents/2020/01/17/2020-00689/request-for-comments-draft-desirable-characteristics-of-repositories-for-managing-and-sharing-data . Desirable characteristics instead of practical implemention. Not be appropriate to comment on how it should be done. 

Jorrit - might a valuable source for finding out what people find desirable.

Jose - suggest to not provide input for now. 

Jose - from Twitter - "What’s an endpoint wrt to a content hash? Are we talking a hash of the text contained in an JSON API response, the text contained in an HTML response, or a hash of a DwC-A dataset? The lack of clarity is odd." - https://discourse.gbif.org/t/toward-reliable-biodiversity-dataset-references/1637/4 and https://twitter.com/dpsSpiders/status/1220336521917628419 . 

Jose - suggest to reply to the feedback 

Michael - provide examples of what is hashed in context of GBIF . 

Jose - 1. reply to the feedback 2. consider changes to the paper to clarify what is being tracked/hashes. 

Jorrit - the response would have to clearly define what we believe the question is. Then answer the question along with providing an example.

Jose - short tweets warrant a short reply. 

Jose - shared preprint with NSF colleagues. Open specimen object folks about to be notified.

Jorrit - Michael and I has a brainstorm on how our work connects with NSId / Digital Specimen Object. Notes at https://github.com/bio-linker/organization/wiki/2020-01-17-Work-Session-Notes .

Michael - if we wanted to keep track of a dataset - we can use dataset/prov hashes to reference the history of dataset over time. If you find a chain of version of a datasets with a DOI involved, then you can infer that DOI is associated with that dataset and all its version. Same approach can be imagined for tracking occurrence records. You'd have dig into datasets and have a way to select the appropriate occurrence data. Zhang et al. (targeting tracking people through census data) using entity resolution by linking likely identifying information. If we had these chains of occurrence records, you can augment the provenance by injecting NSId to establish a link between the ocurrence data provenance and NSId . So, that you can query the provenance of the NSId if you don't have any data (or reference to, hash of, data) explicitly linked to it. 

Jose - what was your starting point for connecting NSid with our current work? How does LSid connect to a digital specimen object? 

Jorrit - envisions NSIds a way to refer to groups of data within a clearly defined "Preston" data universe related to a digital specimen object. 

Jose - what is the content of a digital specimen object? 1. current notion of DwC record 2. related metadata 3. record with augmented data from linked dataset . 

Jose - suggest to define cases to investigate the idea of a digital specimen object. Start with at least a one case that is clearly defined. With a clearly defined case, we can think about what versioning means. 

Jose - the recovery of the infrastructure is still in progress.

(Jose left)

Jorrit - a (use) case that might connect to our work - https://www.globalbioticinteractions.org/parasitetracker/ummz-2020-01-23-notes . 

Michael's transcription of conversation regarding the link above:
Jorrit use case: friends in University of Michigan who manage a parasite collection, provides unique opportunity for trying out linking records that are associated to parasites
Parasites related to host by location, time, taxonomic classification

Case (1) is trivial/uninteresting (all information is included in record)
Case (2) is more interesting because linking is not straightforward (steps described in link; human is involved in step 4

The vision is to replace the steps for Case 2 by a simple lookup of NSIds

Note that physical specimens can be split (e.g. take off skin)

Jorrit - it makes sense for collections managers to use their own catalog numbers, and it also makes sense to use globally unique, persistent IDs 

Jorrit - need to figure out definitions for the neighborhood of the ID (the nodes in a provenance) and the ID itself


## Previous Notes

Jose - We lost 7 of 12 guoda cluster nodes.

Jorrit - NSF Dear Colleague letter sent before deadline . Copies available via https://guoda.bio/dear-colleague-reliable-citations/ . 

Jose - have not yet shared the preprint

Jorrit - I've shared the pre-print my Berlin presentation last week https://10.17605/OSF.IO/9JT24 or https://osf.io/9JT24/

Jose - I wanted to share the preprint with the Alex Hardisty, Wouter Addink, Dimitris Koureas, NSF program director, Ian Owens (sp?) in context of specimen identifiers. Suggest to find a connection between a single digital specimen object (identify/record) and how to track versions of associated data.  Assuming that the digital specimen object identifier will exist, what will be needed to keep track of the history of the digital specimen object. What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? 

Jose - regarding NSF grant / funding - we need two things: 1. we need to make a case (e.g., digital specimen object are coming but they have problems that need addressing) 2. we need to a NSF program / directorate 3. monitor calls for proposals . I have a meeting in Washington on Cyberinfrastructure in February 2020.

Michael - propose to meet Friday @ 2pm .

Michael - uncertainty and confidence in machine learning - how to best use humans to help with machine learning processing. Is there a way to connect this to this work? 

Jorrit - perhaps a way to apply it to call in specimen collection curators to find suspicious references, and help fix / annotate those references . Same for taxonomic names (kind of like name references). For example/ context, see https://github.com/ArctosDB/arctos/issues/2428 . For review report example, see https://travis-ci.org/globalbioticinteractions/scan .

## Previous Notes 

Jorrit shared the following comments on https://github.com/jhpoelen/elliott2019/blob/78af90d7c8887bf6980d661a40196cd34a0adb77/Elliott2019.pdf :

line 24 - "long-term distribution" suggest to drop "long-term"
--> minor

line 26 - "having been reliably referenced using content-based references" suggest to use "using reliable, content-
based, references"
-> minor

line 116 - "no the" -> "on the"
-> minor

line 130 - acronym "[GBIF]" citation still needs fixing.
--> need to check

line 133 - "on data curators, such as institutional repositories," -> "on data curators and institutional repositories"
--> minor

line 159 - IP and DNS need references, readers might not be familiar with either of the two.
--> minor

line 162 - http lingo uses request, or more specifcally, a http get request, instead of query. suggest to add: "a query 
(i.e. http get request)   
--> minor

line 207 - "repositories" suggest to replace with "collection" or "storage facility" . I am not of aware of the term "repository" being used in the natural history collections community.
--> minor

line 220 - Why must the identifiers be content-based? I'd say the identifiers should reliably associate the datasets with their provenance logs. A content-based identifier is such a reliable reference. Suggest to mentioned reliable reference first, then break it down into why some content-based identifiers (e.g., secure content hashes) are reliable.
--> discussed - requirements for reliable and decentralized identifers:1. uniquely refers to a single dataset 2. can be derived from content itself  . Content-based identifiers generated by sha256 secure hashing algorithm from the dataset itself satisfy these two requirements. 

suggested replacement for "The identifiers assigned ... from the dataset. " --> The identifiers assigned to datasets (or provenance data) must differ only if their contents differ. This can be done by deriving the identifiers from the content of the respective datasets. "

line 238 - "that follows" --> "that implements"
--> minor

line 265 - "registered by" --> "registered in"
--> minor

line 400 - "might indeed become far less common" --> "might become less common"
--> minor

line 415 - "URLs are structured according to the Domain Name System" - note that URLs do not need to use domain names.
--> minor

line 446 - "hash registries" --> "hash registries such as the hash-archive.org (Trask)"
--> minor

line 476 - date in text, 11 Sept 2018, does not match with citation (2 Sept 2018).
--> minor

line 492 - whitespace in the hash uri
--> minor

line 496 - "generated by the algorithm" --> "generated by the algorithm in hexadecimal format" . The hexadecimal notation is a property of the Trask hash uris are are chosen because they avoid uppercase / lower case issues. Base64 encoding is more efficient (shorted hashes), but rely on character cases (a <> A).
--> minor

line 520 - perhaps say that we chose to use sha256 algorithm because programs and software libraries to calculate sha256 are widely used and openly available (e.g., sha256sum on linux, http://www.gnu.org/software/coreutils/sha256sum written by Ulrich Drepper, Scott Miller, and David Madore). An additional note is that the length of the content hash is fixed.
--> minor

line 536 - "such format agnostic identification schemes would only prove detrimental" : I assume that you are refering to the semantic content hashes here, not the format agnostic sha256 scheme we use.
--> suggest to replace "format-agnostic" --> "format-specific content-based "

line 655 - "resolves DOIs to data" --> "resolves DOIs to URLs". DOI Handle system resolves DOIs to URLs controlled by DOI registrants. DOI Handle System knows nothing about the data that these URLs serve.
--> suggest to replace "Just as the Domain Name System resolves URLs to IP addresses, the Handle System resolves DOIs to data." ---> "Just as the Domain Name System resolves domain names in URLs to IP addresses, the DOI Handle System resolves DOIs to URLs.". 
---> suggest to drop "When these ... referenced content"

line 752 - "far more" --> "more"
-->minor

Table 1. - (as previously noted by Jose) the responsive URLs totals do not add up. Suggest to double check numbers.
--> suggest to add note that URLs are duplicated across iDigBio and GBIF networks, so total number of urls is expected to be less than the total number urls across the different networks. 

Figure 2-3 - suggest to include start / end provenance hashes citations for each of the described networks. We gotta walk the talk! 
---> suggest to add to the enhancing references with provenance hashes. Include example + description of reference from our own reference list that cites DataONE data network as a whole. 

Poelen JH. 2019d. A biodiversity dataset graph: DataONE.
doi:10.5281/zenodo.3483218. hash://sha256/87de0898919d2212977a586965e930ae45bdd1366073591c808c208a635e2814

Suggest to include the "alternate identifier" feature of Zenodo. 

Example bio
> Keith Richards (krichards@georgia.edu) is a biologist at the University of Georgia, Atlanta. He studies the eating habits of bats and other nocturnal animals. 


# Previous Notes

In reviewing - https://github.com/jhpoelen/elliott2019/blob/8a9deea0b1da2410f74221505859b8721850ae10/Elliott2019.pdf

Jose - suggest to change title to "reliable dataset references"

Jose - suggest to include in abstract - be more specific hash-based identifiers. Also include a clear take home message. Evolutionary vs. revolutionary. 

Jose - paper 1. quantification of the problem 2. preston observatory can be constructed to monitor link-rot and content drift 3. proposed content-hash citation. 

Jorrit - Did you manage to include dataverse.org reference? Suggest to highlight the semantic hash and needs specific implementation. Relevant reference: 
Micah Altman and Gary King. (2007). “A Proposed Standard for the Scholarly Citation of Quantitative Data,” D-Lib Magazine, Vol. 13, No. 3/4 (March). https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1081955

Michael - Working on including the reference provenance / semantic hash. 

Jose - asked Michael to explain cryptographic hash, URI, "well-known"

Jose - linkrot can be temporary or permanent; how to deal with outages
 
Jorrit - suggest to make the distinction between decentralized and distributed - content-hashes allow for decentralized archive schemes. 
 
Jose - Once we have content-based hash identifiers, access to the data would require access to a discovery mechanism and a mapping of the hash to the URL. 
 
Jose - "However, we recognize that trusty URIs can help facilitate content retrieval and processing using a location-based URI prefix and an (optional) extension suffix respectively." --- not immediately why chose to use Trask 
content-based URI and what trusty URI are. 

Jose - line 616: "these repositories should archive data rather than discarding it;" - suggest to make it less open ended: "these repositiories should archive data that could be used in the future."

Jose - line 644: "Content-based identification also allows for interoperability due to the absence of any central authority to administrate data access; a content hash computed from a dataset is guaranteed to match the hash computed by any other agent using the same dataset." suggested to replace "allows" with "helps"

Jose - in "conclusions" - separate paragraphs for the observatories. With this approach content-based identifiers, it becomes possible to quantify and detect linkrot and content drift. . .  Separate paragraph only on the proposed approach of revisiting the way in which datasets are referenced and identified. Yet another paragraph, make a statement why data observatories are still useful when content-based identifiers have been adopted. E.g., no system will behave correctly all the time, observatories can used to check existing systems for incorrect behavior. 

Jose - figure 4. suggest remove the 1..* notation. Introduce multiple locator boxes for (b). Also suggested to include an additional sub-figure that takes a content hash and a URL as an input and leads to verifiable output.




# Previous Notes

Jorrit and Michael discuss latest draft of paper 2019-12-10 version.

Jorrit - about figure 4, remove margins, align process steps, turn "x" into "check", use black-white way to visualize the process steps (e.g., resolve, query, calculate)

https://drive.google.com/file/d/1NY97aCDe-Li0daSAChvoKvCNw1KZW_wl/view?usp=sharing

Jorrit's quote: "If you can't go FAHR, you can't be FAIR"

Michael: I'll prepare figure 4 for publications and make sure that the other figures are consistent with that format (resolution / fonts etc). Updating the captions along the way.

Michael: I'll provide feedback on the reference formats and share them with Jorrit. 

Michael: left to do Acknowledgements, Bios (affiliation), cover letter, last check on author's guidelines, solicit review from Jose. 

Jorrit: after Jose review, solicit editorial review by Pepper. Send example of letter.

Michael: submit! 

# Previous Notes

Jorrit and Michael go over the Jorrit's comments. ">" mark the decisions.

Elliott 2019 Draft 2019-11-26
      Comments by Jorrit
     line 9 - After taking periodic ... -> After taking periodic inventories in period March - October 2019 
> Accept, manuscript updated

      line 10 - remove "over the course of seven months"
> Accept, manuscript updated

      line 12 - "We propose a method for properly tracking and archiving datasets that can be used to guarantee fixed content and encourage long-term accessibility by leveraging content- rather than location-based identifiers." --> "We propose to use content-based identifiers to reliably track and reference datasets while enabling decentralized archiving schemes." 
> Accept, manuscript updated
      
      line 27 - Reference to Elton 1927
> Accept, manuscript updated
      
      line 28 - Suggest to check for references to infrastructure papers for GBIF, iDigBio, etc.
> Accept, TODO add references
      
      line 40 - Citation from 1964! Yes!
> Jorrit needs to read the Garfield reference. 
      
      line 62 - "researchers; over time, ..." --> "researchers because, over time, ..."
> Accept, manuscript updated
      
      line 63 - "it is possible that documented research results become impossible ..." --> "documented research results may become impossible ..."
> Accept, manuscript updated
      
      line 63 - "perfectly reproduce" --> "reproduce"
> Accept, manuscript updated
      
      line 66 - "any resulting gaps" --> "we expect that any resulting gaps"
> Accept, manuscript updated
      
      line 71 - "and URL migration" --> "or URL migration"
> Accept, manuscript updated
      
      line 77 - "40 percent" --> "40%" (consistent with abstract)
> Accept, manuscript updated
      
      line 78 - "In another," --> "Another study (Klein ...),"
> Accept, manuscript updated
      
      line 79 - "in Science, Technology, and Medicine" --> "in the journal of Science, Technology, and Medicine" ?
> Accept, manuscript updated
      
      line 88 - "capturing the existence of" --> "measuring"
> Accept, manuscript updated
      
      line 92 - "FAIR principles (Findable, Accessible, Interoperable, and Reusable)" --> "Findable, Accessible, Interoperable, and Reusable (FAIR) principles"
> Accept, manuscript updated
      
      line 97 - "at the scope of" --> "in the scope of"
> Accept, manuscript updated
      
      line 107 - "a response" --> "a success response" (e.g., 200 OK, 301/302 redirects are followed also)
> Accept with modifications.  
      
      line 178 - "Poelen et al." --> include reference to Zenodo Preston pub
> Accept, doi:10.5281/zenodo.1410543 cites "all" versions, manuscript updated
      
      line 212 - "the content that it does provide is considered more stable ..." --> "the content is more stable ..."
> Accept, manuscript updated.

      line 217 - "Even DataONE, which maintained the highest reliability over time, shows" --> "Even the most reliably network, DataONE, shows ..." 
> Accept, manuscript updated.
      
      line 238 - "until the registry failed to respond, indicating the end of the pages" --> "until reaching the last page or failing to respond."
> Accept, manuscript updated

      line 239 - "GBIF’s URL and dataset totals" --> "For instance,  GBIF's URL and dataset totals"
> Accept, manuscript updated
      
      line 254 - "Access to the data must be mediated by a central authority" --> "Also, by definition, data accessed via URLs must be mediated by a central authority"
> Accept, manuscript updated
      
      line 258 - "put forward by Norman Paskin" --> "(Paskin 1998)"
> Accept, manuscript updated
      
      line 267 - "impact of link rot on URL responsiveness." --> "impact of link rot related to URL responsiveness"
> Accept, manuscript updated
      
      figure 4 caption - "Because URLs point to a known location of a dataset, they do not guarantee either the presence or correctness of the retrieved dataset;" --> "URLs oipoint to a known location      of a dataset, but do not guarantee either the presence or correctness of the retrieved dataset"
> Accept, manuscript updated      

      figure 4 caption - "simply adds a layer of abstraction" --> "adds a layer of redirection"
> Accept, manuscript updated
      
      figure 4 caption - "if a user has access to an archive of datasets, a hash can be used to reliably retrieve and verify a referenced dataset;" --> "A content-addressed dataset can be found by matching against recomputed hashes of available datasets in an archive." 
> Accept, manuscript updated.
      
      figure 4 caption - "well-known search indices can be used to connect users to archives that content-addressed datasets, which can then retrieve verifiable datasets." --> "well-known (online) hash indices can be used to facilitate discovery of dataset locations associated with a specific content hash." 
> Accept, manuscript updated
      
      line 324 - suggest to add: "The content hash is captured in a multi-hash URI (Ben Trask 2015 Principles of Content Addressing, https://bentrask.com/?q=hash://sha256/98493caa8b37eaa26343bbf73f232597a3ccda20498563327a4c3713821df892)      in the form of hash://algo/hash-string , where "algo" is a hashing algorithm (e.g., sha256) and "hash-string" is the content hash generated by the algorithm."
> Accept, manuscript updated.      

      line 362 - Note that only the GBIF/iDigBio/BioCASe observatory excluded content for Zenodo publications. For BHL, DataONE, the content was included with the provenance files."
> Discussed, note made in text. 
      
      line 379 - "However, it does not enforce any constraints on the associated resources." the DOI handle system *does* enforce constraints: when DOI members are not resolving their DOIs      reliably, they are booted off the system. However, they do not guarantee that DOIs will remain accessible. This is the responsibility of the DOI member/publisher. A DOI member/publishes      that no longer wishes to resolve their issued DOIs is expected to hand-over the responsibility to another party.
> Discussed. DOI might not redirect to a URL, but direct return data. Consider that hash uris can be embedded inside of DOIs like: doi:10.123/hash://sha256/12345 is a valid DOI . A "trusted" DOI.
Note added to manuscript, needs some work. 

      line 406 - "we propose that not only can dataset references be made reliable, the implementation of information systems that provide such reliability need not make any demands on the existing infrastructures and operations of institutional repositories." --> "we propose dataset reference scheme that is reliable and can be supported by existing infrastructures and operations of institutional repositories."
> Discussed. 

      
      line 411 - "Because of the apparent lack of dedicated infrastructure for preserving the digital biodiversity record, reference rot often results in data loss." : suggest to cut the line. I think the prior line already captures that existing system aren't sufficient by saying "published biodiversity datasets".
> Accept. Manuscript updated.

Jorrit suggests to add a reference and small discussion on semantic hashes. See Tobias Kuhn trusty nanopubs papers. 

Jorrit shared ideas on how to visualize URLs / DOIs / content hash dynamics for figure 4 .

Michael - next steps are finishing figure 4, adding references and polishing the text + formatting for publication.

Michael - to send out updated manuscript + next steps + requests for help (references)

# Previous Notes

Jorrit and Michael go over the comments that Jorrit shared earlier. Decision are prefixed with ">".

Highlevel comments:

0. Section on provenance looks great! 
1. Suggest to go through the text and associate as least one reference to a claim made in the text that we do not provide evidence for.
> Accept - Michael to ask Jorrit for help when needed.

2. Suggest to add a diagram to compare the traditional location-based architecture (single copy, single location, mediated by central authorities dns/doi, medium specific, no clear way to verify authenticity of retrieved content) with the content-based architecture (many copies, many registries, medium agnostic, authenticity of retrieved content can be verified).
> Accept - Michael to draft a figure to visualize location-based vs content-based reference resolution.

Detailed comments:

re: Title

current: Toward More Reliable Biodiversity Data References
suggested: Toward Reliable Biodiversity Data References
> Accept - "Toward More" same as "Toward"


re: Abstract

Suggest to drop "despite major investments in digital data publication platforms" --- we don't discuss money in our article and "major investements" is not clearly defined. 
> Accept - money not main topic of paper

Suggest to replace: "Our existing centralized data infrastructures have grown accustomed" with "Our existing data infrastructures have grown accustomed" --- by dropping "centralized" we avoid distracting discussions on what is considered centralized. I think that discussing the nature of URL is sufficient to highlight the brittleness of URLs. 
> Accept - No need to bring up centralized architectures yet, avoid unnecessary friction due to multiple possible interpretations of "centralized". 

re: Introduction

"Through well-established protocols and institutional support" --- suggest to add references about current practices in natural history collection management. Perhaps Hortal, J. et al., 2015. Seven Shortfalls that Beset Large-Scale Knowledge of Biodiversity. Annual Review of Ecology, Evolution, and Systematics, 46(1). Available at:  https://doi.org/10.1146/annurev-ecolsys-112414-054400. helps track down helpful references.
> Accept - thanks for the reference! Perhaps also https://spnhc.org/reference-books/ . E.g., 
> Storage of Natural History Collections: Ideas and Practical Solutions
> Rose, C.L. and de Torres, A.R., editors, 1992 (reprint 2002)
> ISBN 0963547607

"However, these aggregate views are subject to change as their underlying digital source data changes or becomes inaccessible." --- suggest to appending that we provide evidence to support this, or some other study that supports this statement. 
> Accept - our results support this claim; will look for any relevant study

"Although efforts have been made to keep track of changes in digital networked resources" --- suggest to provide example how these changes are made, or drop the statement. For example of iDigBio / GBIF method to detect changed records, see  https://github.com/bio-linker/organization/wiki/dwca-diff . Also, Zenodo keeps track of changes by locking content after publication. Publications use adhoc naming schemes to distinguish different versions or rely on authors to publish their amended datasets separately (e.g., see  https://github.com/globalbioticinteractions/globalbioticinteractions/issues/164).
> Accept - also, Jorrit linked the FORCE data citation guide that encourages including version numbers in references; find at https://www.force11.org/datacitationprinciples // Data Citation Synthesis Group: Joint Declaration of Data Citation Principles. Martone M. (ed.) San Diego CA: FORCE11; 2014 https://doi.org/10.25490/a97f-egyk . Also WoRMS (taxonomic names) keeps history of edits (modified at X by Y), GBIF IPT keeps a version number for shared archives (e.g., 1,2,3,4,5) in combination with last modified date. Same for DwC-A also some modified date (from https://dwc.tdwg.org/terms/) - http://purl.org/dc/terms/modified . All this seems consistent with common use of file modified / created dates and embedding version information in filenames.  
> Give some examples

"we are currently faced with a growing body of digital data that changes daily and can disappear with the push of a button" --- suggest to add something like: our studies shows that our growing body of ...
> Accept - our results support this claim

"Our study is not alone in providing evidence that suggests that networked, location-based access to digital objects is an unreliable mechanism for providing continued access to the unaltered original work." --- add references to support claim.
> Accept - we already have references that touch on this, just need to mention them alongside this claim

re: Problem Characterization

"Uniform Resource Locators (URLs)" --- add reference to URL specification.
> Accept - https://www.w3.org/Addressing/URL/url-spec.txt 

"This uncertainty is cause for alarm for researchers;" --- do you have evidence to suggest that researchers are alarmed? Please add reference. 
> Accept - Suggest dropping or watering down -- "...might be cause for alarm..."

"every month, the integrity of the scholarly record itself is damaged when existing references become reliable due to the loss of access to the data they reference." --- why every month?
> Accept - Suggest "over time", etc., avoid some exact measure of time

"Any work that is referenced but cannot be found or accessed fails to meet the expectation of FAIR (Findable, Accessible,Interoperable, Reusable) data for scientific research (Wilkinson 2016)" --- suggest to be more specific to avoid blanket statement (FAIR is rather vague and broad by definition). Suggest to focus on "F1. (meta)data are assigned a globally unique and eternally persistent identifier." or other specific principles. 
> Accept - We show that using URLs as identifiers do not satisfy the first FAIR principle: "F1. (meta)data are assigned a globally unique and eternally persistent identifier." (Wilkinson 2016).

"Finally, we propose a method for referencing and serving biodiversity data in a way that is FAIR
(Findable, Accessible, Interoperable, and Reusable) (Wilkinson 2016)." --- suggest to be more specific or use language like - "works towards" or aligned with the FAIR principles.
> Accept - content-based identifiers provide globally, perhaps eternally persistent identifier, more in line with F1 of FAIR

Figure 2. Legend - Percent Responsive "+" marker inconsistent vs. "x" used in the figures.
> Accept - oops! Need to check/update legend.

"Overall, 30% of URLs across the five networks became unreliable at some point over the period of
March 2019 through October 2019. Of those unreliable URLs, 48% were unstable, 22% became repeatedly
unresponsive, and 70% were at best only intermittently responsive. For 4.88% of successful queries, the
URL failed to respond to the next query. For 3.93% of successful queries, the URL provided different
content the next time it responded when queried." --- suggest to include a measure of variance.
> Accept - include range across network (e.g., 20-50%); do the same for the abstract; also round to nearest percent . 4.88% -> 5%

re: Dataset Retrieval Using Hash References

"Both the referenced dataset and its provenance are available online at zenodo.org (Poelen 2019)" --- suggest to include reference to Internet Archive publication for completeness at  https://archive.org/details/biodiversity-dataset-archives . The tracked content versions in GBIF/iDigBio/BioCASe preston archive was not added to Zenodo for pragmatic reasons. Please also note that in our scheme, duplication of content across platforms does not lead to ambiguous data references, but many copies of the same reliably addressed content.
> Accept - ... also can visualize this in diagram
> Side note - can search https://hash-archive.org site; might even include a screenshot

"Although DOIs can and have been used to reliably identify both physical and digital entities in certain contexts, on close inspection it becomes apparent that the DOI Handle System used to associate DOIs with online resources via URLs subjects the use of DOIs to the same instability and unresponsiveness that can affect URLs." --- DOI are identifiers for digital objects. Suggest to rephrase like: "DOI are used to identify digital entities, however ... [argument that they are not reliable]"
> Accept - original wording is confusing and needs references; could be stated more simply; drop the statement that DOIs identify physical entities (they don't)

re: DOIs for Datasets and Queries
"In an article proposing HTTP-URI-based stable identifiers for biological collection objects" --- suggest to connect HTTP-URI based schemes with the URLs that are mentioned in the paper. I suspect that most people think of URLs as HTTP-URI . 
> Accept -- suggest to state earlier in the discussion that we assume that URLs are expected to resolve through HTTP and DNS to retrieve content -- common use of retrieving contents using URLs is using HTTP and DNS

Re: DOIs --- suggest to acknowledge the success of DOIs and that they are primarily used to let publishers put out digital content (apologize for any repetitions here), through a membership scheme, by temporarily renting the ability to associate digital content with a DOI, similar to how an institution might rent a domain name with a domain name registrar. This scheme, just like domain names, has been widely adopted, but mainly as a temporary and easy way to serve content using a communication medium that now happens to be in wide use.
> Accept - it's important to acknowledge that DOIs are great for lots of things, just not for this particular application; also make parallel between DOIs and DNS

re: What it Means to Preserve Data
Suggest to make the distinction between registering data (e.g., associate a hash with one or more physical locations) and archiving data (storing the bits and bytes). Register a data with an index, archive data in a repository. Perhaps the diagram I mentioned earlier will help visually support this distinction.
Note that content can still be restricted by registering its hash, but putting access controls on its contents. This might be relevant in cases where reference need to be made, but content needs to be embargoed or otherwise prevented from being accessed openly.
> Accpet - note distinction that exposing index doesn't necessarily expose access to the data; aligns with FAIR principle that allows for authentication
> Note -- DNS is good example of index

Jorrit - focus on flow of the article, trimming and editing can wait until all comments have been applied

Jorrit - in shared drafts, maybe add line numbers / double spaces

Jorrit - let me know which sorts of references I can help with; make a list

Michael - will do it FIRST THING Thursday

Jorrit - discuss signing of dear colleague letter, feel free to add comments


# Previous Notes

Jose - break up reference example section into "concept" vs "implementation" (proving the concept plus extensions to the basic idea). First show step of moving from location-based ID to content-based ID, THEN introduce supplemental prov hash

Jose - Paper is too short on concept relative to amount of justification/implementation/results

Jorrit - Agrees that provenance story should be expanded to help biodiversity scientists understand that they do not need to change the way the work currently and that automated tools can be developed to help reliably reference and manage their datasets. 

Michael - should we use archive or registry classifiers for the biodiversity data network that we monitored?

Jorrit- suggest to focus on the data, and let the metrics do the talking. 

Jose - purpose of iDigBio is not to provide access to datasets, but to records. We are talking about datasets. iDigBio hosts the most recent data to provide access to the most up-to-date results. 

Jorrit - The indexing of most recent datasets can still be reliably referenced if the content hashes of the datasets from which the record was mined was included. 

Jose - include some advice to the aggregators on how to implement more reliable data citations. The approach should be considered by aggregators. 

Jorrit -  in discussing next steps: 1. submit paper 2. revisit existing data processing techniques using preston data using existing infrastructure 3. make needed improvements to infrastructure 4. outline plan Jan - May 2020 to run dataset and record-level identifier data experiments. 5. submit abstracts to conferences (e.g., TDWG in DC Autumn 2020). 

# Previous Notes

Jose - suggests to include a section on FAIR, brings up concerns about DOIs

Jorrit - suggest to drop referencing DOIs. 

Michael - 

Jose - suggests to elaborate on DOIs in the discussions . Use of hashes can be complementary of DOIs .

Michael - need to specify the context that we 

Jose - using hashes as identifiers increases reliability, suggest to include ideas to help measure the reliability of the DOIs. 

Jorrit - Need to include current DOIs Handle best practices for DOI registrants . 

Jose - explain what extra the observatories provide to help make data references more reliable.

Jose - Read and reference the paper "Toward Unique Identifiers" -- https://ieeexplore.ieee.org/abstract/document/771073/

Jose - 



# Previous Notes

Jorrit - Plazi folks use the term "query DOIs"

Jorrit - maybe Preston observatories make more sense at the data provider level? A selling point -- institutions can still host their data, but it can also be duplicated across external repositories. Use words like "publications" and "inventories" instead of "immutable objects"

Jorrit - GBIF etc. already list the hash but do not allow searches by hash

Michael - On the Availability and Stability of Biodiversity Datasets --> Toward ...

# Notes

https://uflorida-my.sharepoint.com/:w:/g/personal/mielliott_ufl_edu/ESPE2DedUOlLi8szpWaAktMBYbT9dq_cO5dlwqgI2flKYQ?e=rti6AL

Michael reads draft outloud.

Jose: BioCASe / iDigBio / GBIF figures look the same. 

Jose: general comments:  last figure: I cannot visually (all observed figures) what are the step functions in the URLs?

Michael: time scales are different for preceding figures: the steps can be explained by addition of DataONE and BHL observatories.

Jose: suggest to use same scales so that you can visually compare the figure

Jose: 1. suggest to tighten our claims. E.g., title suggests preservation. Should include referencing and citing and uniquely identification 2. our big deal is preservation is facilitated by using content-based identification. 

requirements / conditions for preservation
1. hash based identifiers ( )
2. long-lived stable robust repository (to store data) 
3. using well-known repository (should exists)

for the citing:
1. not only availibility of identifiers that remains unique
2. not just preservation of underlying data 
3. social buy-in / adoption (this might not be easy)

Suggestion to use "uniquely identify" instead of "cite": "we propose a key element needed to reliably reference / cite datasets". 

Speaking about inventories: periodic automatic ok, "systematic" superfluous

About statistics: expectation: linkrot/ content drift increases over time. Do we have a sense for the rate of linkrot / content drift ? Perhaps make an extrapolation: at this rate . . . in 20 years we'll expect . . . 

Linkrot - not just failure of server, but also related to network failures, ssl certificate expiration, IP-based blocked, 

"much needed and necessary method for referencing . . ."  --> one of the other . 
 
unstable / very unstable --> do we need the very? 

preservation -> the need for at least one repository with a stable well-known access point. 

include a reference a preston and elaborate al little on how to establish repositories. 

about organization of the paper: 2 claims: (1) we have a problem and (2) we have a solution . Suggest to add a section on the solution. E.g., "*identification* of data" / uniquely referencing other section: "leveraging hash-based identification for preservation." . Solution for unique referencing and preservation . 

Suggestion to characterize our obervatories as a solution and apply same metrics to compare to other networks. 

Jorrit: suggest to include abandoned URLs in the figure 1. 

Jose: related to examples: suggest to use a example from iDigBio. Or alternative, this reference could have been any reference because this is an wide spread issue. 

Jorrit: ensure to describe GBIF etc. as data registries. 

Jorrit: URL Health ->  URL reliability

Jorrit: an error page is also a content. We only observed HTTP 200 OK content, including redirected ones.

Jorrit: not opaque identifiers --> but location-based identifiers / not transparent identifiers, but content-based identifiers. 

 

# Previous Notes

Michael - helped Parth get exposed to inner workings of our provenance logs.

Michael - citations guidelines https://github.com/bio-guoda/preston#generating-citations . how to find these prov and datahashes? 

Jorrit - https://github.com/bio-guoda/preston#finding-copies-with-hash-archiveorg / datacite.org / https://search.datacite.org ~ free text search on exact hash / the nice qualities about these hashes is that their are unique and can be easily indexed.  For instance https://search.datacite.org/works?query=2a5de79372318317a382ea9a2cef069780b852b01210ef59e06b640a3539cb5a lists all published Preston dataset graphs indexed through Zenodo.

Michael - I can't find the example reference's hashes in datacite.org!
  - Example reference form Preston wiki
  - Levatich T, Padilla F (2017). EOD - eBird Observation Dataset. Cornell Lab of Ornithology. Occurrence dataset hash://sha256/29d30b566f924355a383b13cd48c3aa239d42cba0a55f4ccfc2930289b88b43c accessed at http://ebirddata.ornith.cornell.edu/downloads/gbiff/dwca-1.0.zip at 2018-09-02 with provenance hash://sha256/b83cf099449dae3f633af618b19d05013953e7a1d7d97bc5ac01afd7bd9abe5d .

Jorrit - when searching for b83 in history, found:

$ preston history | grep b83 <hash://sha256/b83cf099449dae3f633af618b19d05013953e7a1d7d97bc5ac01afd7bd9abe5d> <http://purl.org/pav/previousVersion> <hash://sha256/c253a5311a20c2fc082bf9bac87a1ec5eb6e4e51ff936e7be20c29c8e77dee55> . <hash://sha256/7efdea9263e57605d2d2d8b79ccd26a55743123d0c974140c72c8c1cfc679b93> <http://purl.org/pav/previousVersion> <hash://sha256/b83cf099449dae3f633af618b19d05013953e7a1d7d97bc5ac01afd7bd9abe5d> .

Jorrit - now provenance logs are also indexed by hash-archive.org . For example:https://deeplinker.bio/09574d9c1330c2b1bec9b7bf3a55ab9273bedbfed78affd70a058a1a25e052d2

Michael - am focussing on creating figures next and patching the qualified generations for older provenance logs

Michael - used vector space models to find similarities across a set of documents. ~22,000 news articles, created index that assigned differents to each the in articles; the weights were calculated using tf-idf 
Book - https://nlp.stanford.edu/IR-book/

Jorrit - question about archiving, publishing and retrieving:

1. What is standard layout of a zenodo compatible publication? constraints are: quota (50GB, per single publication, sum of all file sizes in publication), no folder, just files (no hierarchy), a smart README facilitates discovery.

For previous DataONE pubs - hashes where grouped by a 2 hex hash prefix and tar-gzipped into 256 seperate files. Design motivation - parallel access, spread content across smaller files (no one big ass file), facilitate lookup: preston remote features checks for content in preston tarballs based on hash prefix. 

2. How to distribute content across Zenodo publications to conform to quota?

a. split prov from data, keep data elsewhere (deeplinker.bio) 
b. same, but publish data in separate publications (how to partition?)
c. keep crawls together prov+data, split when needed across pubs (how to split?, how to avoid duplication of data across versions of a specific data observatory?)

3. For a specific data observatory are new pubs a new versions or are more like "volumes" of journal, so no version, but entirely new publication. How do you logically group or connect these data publications. Keywords? Publisher? Community "preston gbif archiving fan club".


1. When a provenance log is created, the full provenance "preston ls" and its indexes are republished to a new publication
--> every crawl is associated with a full snapshot of the provenance at the time of the crawl was completed
--> every crawl knows which crawls came before it
In the provenance, every hash has a "wasGeneratedBy" that points to the crawl that first generated it
--> so if we can know the location of the published provenance associated with a crawl, and that provenance is associated with a set of new data produced by the crawl, we can say
--> If I want to find hashA
     - the prov will say "hashA was generated by crawlT"
     - crawlT produced provT
     - provT is associated with dataT
     - therefore dataT contains hashA

archive a1 first seen by prov p1

prov pubs contain:

    1. README with prov, provindex hashes 

    2. flat list of prov and provindex files


data pubs contain:

    1. README with generating prov + provindex hashes + list of data hashes (or use some kind of bloom filter) + considering shortning the hash to 10-14.

    2. flat list of provindex files?

    3. tar balled partitioned (complete/incomplete collection of) data files first found in prov / provindexes


how to merge / split? ~ 40 provenance logs now.

Jorrit: Re: ebird related provenance hash now indexed through hash-archive.org - https://hash-archive.org/sources/hash://sha256/b83cf099449dae3f633af618b19d05013953e7a1d7d97bc5ac01afd7bd9abe5d

# Previous Notes

1. 

Jorrit - if https URLs are used it assumes that the server that provides access to the referneced datasets keeps their SSL certificates up to date; also assumed that the client as added the root certificate to their trusted certificates. Old browsers might not be able to access content through https -- also affects Java (aka Preston); Java has its own authority for trusted URLs -- this was preventing Preston from accessing some servers. It could throw off our Link Rot counts!

Jorrit - started OBIS and ALA observatories

Parth - looking into collecting Preston logs to document the different logging formats for past downloads so that we can properly retroactively create qualifiedGenerations

Jorrit - open an issue in idigbio-spark about dwca2parquet (in prestonUtil) unzipping/etc. files that have already been processed (the core.parquets are fine) -- https://github.com/bio-guoda/preston-scripts/blob/master/dwca2parquet.sh

Jorrit - Preston's Readme shows a method for citing Preston observed datasets
https://github.com/bio-guoda/preston#generating-citations

# Previous Notes

Jorrit - HDFS issues may be due to compute nodes and HDFS nodes sharing the same node; e.g. HDFS uses the disk space needed to run the compute nodes, then those compute jobs are killed. It might be due to unequally distributed data in HDFS.

Jorrit - Can't do much with applying Zhang et al to the entire text corpus since HDFS/Spark is having issues. Making progress on infrastructure issues see https://github.com/bio-guoda/guoda-services/issues/77 .

Michael - Paper defining "Reference Rot" as the combination of "Link Rot" and "Content Drift" -- https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0115253#pone.0115253-Hiberlink1 . The "first" article eference on link rot is no longer available.

Jorrit - "graceful retirement" ~ removal of reference from a collection of urls (e.g., registries)

Michael - usage of registries makes the topic "less" generation. 

Jorrit - should we start monitoring retired URLs? (for the purpose of understanding the behavior of gracefully retired URLs)

Michael - maybe, if it supports the narrative of the paper, we could just query every no-longer-tracked URL to see if it's no longer active or provides the same or different content

Parth - familiarizing with Preston; analyzing download logs; 

Jorrit - added OBIS and ALA as network "seed" - adding functionality to crawl these networks. https://github.com/AtlasOfLivingAustralia/biocache-store/issues/272 . Have yet to release preston version with ALA support

Jorrit - network seed . "preson seeds" . "preston track -u https://obis.org"

Michael - suggests to keep ALA and OBIS separate. 

Jorrit - see seed default https://github.com/bio-guoda/preston/blob/master/src/main/java/bio/guoda/preston/cmd/CmdUpdate.java

Jorrit - DataONE first log at https://deeplinker.bio/8c67e0741d1c90db54740e08d2e39d91dfd73566ea69c1f2da0d9ab9780a9a9f also archived @ Zenodo and Internet archive

Michael - how do you combine existing preston observatories ? See https://github.com/bio-guoda/preston/issues/8 . See also https://github.com/bio-guoda/preston/blob/master/architecture.md#simplified-hexastore 

Jorrit - here's how to setup a data observatory: https://github.com/bio-guoda/preston#running-periodically .

Jose shared by email that the NSF report was approved.

## Previous Notes

Michael: short overview of NSF report writing

Michael: about the paper - hoping to spend a day of week on it. Am currently working on the methods section, and need help with the literature research and results sections. 

Michael: mention numbers from related works content drift / link rot + then relate these numbers to biodiversity networks to support that content drift / link exists.

Michael: have an outline with all the sections with main points to be made. 

Jorrit: suggests to publish all of the dwca archives elsewhere. 

Michael: committing to sharing a draft of (very annotated) outline with bullet points.

Jose: Icaro is going to be working on other things.

Jorrit: infrastructure issues are https://github.com/bio-guoda/guoda-services/issues . Specific to HDFS outage: https://github.com/bio-guoda/guoda-services/issues/77 . 

Jose: lets wait for Ron on resolution. Consider building a new system from scratch. 

Jose: when writing the report, I noticed that the Zenodo doi's could not be resolved within the reporting system. Suggest to deposit data into NSF supported public access repository.  

Jorrit / Jose / Michael: decided to finish paper by end of Sept and submit to suggested journal. 

## Previous notes

Jorrit - related to claims made in the NSF Report - suggest to use anecdotal evidence / examples in https://github.com/bio-guoda/preston/blob/master/analysis.md . See also https://github.com/bio-guoda/preston#compare-versions . 

All - we are aiming for a final draft of the NSF report next meeting, 3 September 2019.

Jose - NSF just changed their requirements related to paper - will include this in the draft comments. See related email including "Changes have been made to the process for including publications in your project report in order to satisfy the Public Access requirement." 

Jorrit - thinking of making a new Preston release. Was wondering which features should go in? qualifedGeneration and version (optional). 

Jorrit - what to do with the reprocessing to include the qualifiedGeneration of previous crawls. 

Michael - suggest to reprocess older logs and derived qualifiedGeneration from it. 

Jorrit - given the older provenance logs, you can generate only the "missing" qualitiefGeneration statement and append those to the existing log(s). So, the version history of the preston archive would include a non-crawl log that appends the needed qualifiedGeneration statements of the older logs. Please see https://docs.oracle.com/javase/7/docs/api/java/util/UUID.html for inspiration on generating uuids for the re-process events. 

example of reprocess:

```
$ echo -e "<bla> <bla> <bla> ." | preston process 
<https://preston.guoda.bio> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#SoftwareAgent> . 
<https://preston.guoda.bio> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Agent> . 
<https://preston.guoda.bio> <http://purl.org/dc/terms/description> "Preston is a software program that finds, archives and provides access to biodiversity datasets."@en . 
<4f9a0b05-f757-463b-bd89-95f0d67ccfff> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Activity> . 
<4f9a0b05-f757-463b-bd89-95f0d67ccfff> <http://purl.org/dc/terms/description> "An event that (re-) processes existing biodiversity datasets graphs and their provenance."@en . 
<4f9a0b05-f757-463b-bd89-95f0d67ccfff> <http://www.w3.org/ns/prov#startedAtTime> "2019-08-27T18:36:19.331Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> . 
<4f9a0b05-f757-463b-bd89-95f0d67ccfff> <http://www.w3.org/ns/prov#wasStartedBy> <https://preston.guoda.bio> . 
<0659a54f-b713-4f86-a917-5be166a14110> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Entity> . 
<0659a54f-b713-4f86-a917-5be166a14110> <http://purl.org/dc/terms/description> "A biodiversity dataset graph archive."@en .
<hash://sha256/f25f8c8c3aa93206c927d820bdb7a59c3a50dcf9b2fc26b31eaa89ce2b1b6317> <http://www.w3.org/ns/prov#usedBy> <4f9a0b05-f757-463b-bd89-95f0d67ccfff> . 
<bla> <bla> <bla> .
```

Jorrit - suggest to review the program for biodiversity next and glance of the "infrastructure" themed sessions to get a sense for the status quo. https://biodiversitynext.org . 

## Previous Notes

Jose - Deeplinker.bio domain is now managed by ACIS. Main contact: Ron. 

Icaro - detecting different field with different values took too long, stopped the job after two hours. I decided to change the method - creating an index for unique field values and create a unique identifiers for individual rows. With the iDigBio datasets there's a uuid column, no need to create a row identifier. Each column occupies ~5-6 GB data. Now taking many columns, grouping rows by columns to find duplicates. Deciding what columns to use for detecting duplicates. We have the iDigBio folks locally, so we might be easier to figure out potential duplicates. 

Jorrit - here's an existing page https://github.com/bio-linker/organization/wiki/dwca-diff that describes how gbif / idigbio detect existing/new records. 

Michael - wrote a new version of the abstract - 

Jose - abstract looks fine, proceed to the next phase of writing the paper.

Michael - planning to finish the graphs, create paper outline, research prior work

Jose - about the title - suggest to use terms like: stable datasets.

Jose - is it possible to group the % linkrot / content drift by data aggregation network? We should be sensitive to making sure that we capture the order of magnitudes of number of datasets. % are not necessary enough to get a good of sense of the "quality" of the network. Include size of the URL "population". 

Michael - am going to start with the result section. Any suggestions?

Jose - introduction / problem description / proposed approach / valuation of result - suggest to write as much as you can about each one. Provide a low-hanging fruit / brain dump rather than complete final version. 

Jorrit - which journal to submit to?

Jose - suggesting Bioscience journal. https://academic.oup.com/bioscience 

Jorrit - suggest to Michael to check author guidelines for the journal.

Michael - what is up with the Jenkins server? 

Jorrit - not sure, I think Ron is working on it, not sure when it supposed to be back up. 

Michael - about the NSF EAGER Report - 

Michael - We need to look into reason for the many changed content in 2019-02 and the lack of crawling of URLS in 2019-03 . Thinking of splitting the changed content into "new url, new content" vs "existing url, different content". Idea to give URL its own fixed Y coordinate. Perhaps order by domain name to make it easier to see the life history of a URL. 

Icaro - node 6 was fixed, not sure whether the node is now active in the cluster. Node 11 still down. Personally, I would like to have different software on the machines to make it easier. This takes time, and we don't need to urgently. What we can do is recovering the node 11, and move on different software when needed. 

## Previous Notes

Jose - Matt came to ACIS and worked with Dina on domain migration. 

Icaro - tried to work on the entire datasets, I had problems with the cluster. We found that mesos06 was in read-only mode, tried to restart machine, required disk check. Manual work is needed to finish rebuilding the mesos06 - suspect to have to replace the hard disk. Need to figure out the rebuild the mesos06. Mesos11 and mesos06 are now have troubles, causing possible replication and peformance issues.

Icaro - we have more than 200 fields, but for detecting duplicate specimen, we only need 10 fields. Thinking of creating columnar files with a subselection of the entire dataset. Wanted to reduce the data, but memory issues were reported. 

Jorrit - maybe we can work through the examples for worksession including memory and caseSensitive option session. https://github.com/bio-guoda/preston-scripts for example . 

Icaro - some columns seems to have been duplicate. 

Jorrit - could you please open an issue https://github.com/bio-guoda/guoda-services/issues/new to detail the problems that you encounter? Please open issue any time you encounter these kinds of issues, including mesos06 / mesos11 failures. 

Jose - would like to submit the NSF report in the next 30 days, before the end of 30 Aug 2019, sooner if possible. One possible way to make progress is to start filling out the paragraphs. I'd like to volunteer Michael to take the lead. 

Michael - Google Doc for NSF report is available at https://docs.google.com/document/d/1IUHb-tZd5drh3RmiMgoicqzMimL6sxh9wyeGfgbJibw/edit?usp=sharing

Michael - about the linkrot paper figures - https://github.com/bio-linker/linkrot-contentdrift-figures

Jose - two things that need clarification - (1) if a URL cannot be resolved, do we assume that it has changed. For example, if it is a network issue, it cannot be resolved? What are the different kind of URL changes? Change in domain or change in last parts of the URL? (2) re: content drift - yellow part in graphs? 

Michael - the yellow parts indicate that URL produced content that as different from previous content, or the first content ever produced by the url. 

Michael - next steps are parsing out error messages vs. valid content, visualize content drift and link rot using URL status time series, global statistics like average life expectancy of a URL / shakiness metrics, investigate suspicious crawls (e.g., )

Michael - Paper abstract:  

Jose - each logic point of the abstract should have a corresponding section in the paper.

Jorrit - Intro, Results, Methods, Discussions? (based on his abstract draft)

Michael - I'll volunteer to merge the abstract and solicit comments by email . 

Jorrit - about https://github.com/bio-guoda/preston-scripts . 

Icaro - Mesos06 has been fixed by Nicolas - mesos11 is still down. 

Michael - about parquet files - aggregates of all versions in time. Is there a way to only include data from a specific crawl? 

Jorrit - Yes, just select only the dataset hashes that were included on that specific crawl using the ...#derivedFrom column in the parquet records. 

Michael - if someone only want to have the most recent data, how do they cite that? How to cite a subset of all of Preston. 

Parth - My name is "Parth"

Icaro - I can imagine a scenario to assign bits (include / exclude) to select rows from datasets in a specific Preston dataset provenance graph , only producing a small datasets to annotate the rows that need to be included, rather than including >> GB full annotated dataset. 

Jorrit - one idea is to introduce coordinates like: hash://sha256/a234 : filename : line number e.g. hash://sha256/a234:occurrence.txt:2023 / hash://sha256/a234:occurrence.txt:100/103 .



## Previous Notes

all agreed that next meeting will be 20 Aug 2019

Jose - project report is due in 90 days. Action item for next meeting.

Jose - about abstract - as reader, I'd like to know what link rot and content drift is. Link rot is the disappearance of ... (add definition link rot), same for content drift. Then say, these two problem affect occurs in the biodiversity datasets . . . 

Jose - abstract should clearly express what the paper is about. 

Jorrit - start with the context =biodiversity data network / state the problem - Researchers now use derived data from aggregators in their research without a way to properly cite and archive them. This means that the research cannot be reliably reproduced. - now link the problem to link rot / content drift by showing the URLs and DOIs are used to point to meta-data. We show that these URLs and DOIs are subject to link rot and content drift. We propose to re-introduce digital collection management via xyz to prevent link rot /ccontent drift and make research reproducible. 

Jose - suggest to state as a general problem, then use biodiversity data network as a example - when using dynamic datasets it is often the case that you can no longer retrieve the exact copy of the data used. Currently, this problem arises in the current practice of using data from biodiversity data aggregators. 

Michael - I noticed data drift not content drift. Is it the same? 

Jorrit - see https://www.stm-assoc.org/2015_12_01_Digital_Publishing_Burnhill_hiberlink.pdf .  

Jose - use prior work as an opening for the abstract

Jorrit - suggest to do some more literature research on the topic, discuss more later in the meeting

Preventing Link Rot and Content Drift in Biodiversity Aggregators

    Abstract: In this paper we evaluate the extent of link rot and content drift that results from current biodiversity aggregation practices, then demonstrate how to avoid[?] these issues by tracking changes in collection data and provenance [does Preston deserve a mention here?]. Link rot and content drift occur due to the use of unreliable referencing techniques, namely URLs, that neither uniquely identify data nor guarantee future accessibility. One alternative is to use content-derived identifiers that are both deterministic and unambiguous [see question #1]. This approach allows biodiversity data to be versioned and archived reliably so that no data is lost and experiments that use the data are reproducible.

    Add related work?

    Add specific results about frequency of link rot / content drift?


Questions

    Is the objective of this paper to

     expose temporal data issues o

    r to eliminate them?

    What is our exact solution for handling link rot / content drift? (more specific than "using Preston

    Lots of insight in reference #2

    What is our exact definition of content drift? Is there an already-established term that means the same thing?

    Data Drift

    Google Search gives lots of hits for this term (no hits for "content drift")

    Google Scholar gives zero hits for either "data drift" or "content drift"

    "Concept drift" seems to be an equivalent to "semantic content drift" and "semantic data drift"

    From reference #2:

    Binary content drift: the bits of a file change but the information does not, producing a different hash (e.g. order, spacing, format, compression changes, etc.)

    Semantic content drift: information changes

    How much of a front seat should Preston get? Is Preston itself the “solution” or just an example of implementing our methodology?


Michael - ambiguous preston.acis.ufl.edu vs deeplinker.bio usage. 

Jose - is the preston.acis.ufl.edu a mirror or main source. 

Jose - setup a meeting with Ron to help sort out the details. 

Ron - to send diagram / text diagram to help 

Michael - has prepared some changes to address https://github.com/bio-guoda/preston/issues/11 

Jorrit / Michael - discussed technical details + abstract approach

Michael - word2vec ~ using tensorflow 

## Previous Notes 

Jose - would like to move deeplinker.bio domain as soon as we can 

Michael - preston UFL server is getting the

Jorrit -  discusses https://zenodo.org/record/3251134  / 
Preston index file:  https://zenodo.org/record/3251134/files/2a5de79372318317a382ea9a2cef069780b852b01210ef59e06b640a3539cb5a
contains:
hash://sha256/89926f33157c0ef057b6de73f6c8be0060353887b47db251bfd28222f2fd801a

Preston provenance log:
https://zenodo.org/record/3251134/files/89926f33157c0ef057b6de73f6c8be0060353887b47db251bfd28222f2fd801a

Provenance log contains all the datasets (urls + hashes) found in a particular biodiversity dataset network.

Jorrit - claims to have turned zenodo into a distributed database, suggests to introduce this method to measure data dynamics 

Jose - use phrase "distributed provenance-aware repository" instead of "distributed database".

Jose - fair to say that we need this kind of scale to provide necessary building blocks for doing large scale linking of biodiversity data knowledge .  

Jose - in investigating duplicate records, we used humans (= experts) to establish a provenance of records and reach our conclusion. Use provenance to help assist entity extraction. 

Jose - starting writing the data access paper by -> abstract <- or method / writing helping to reach a common understanding / 

Jose - have submitted a paper on "virtual specimen" , a digital entity that is linked to a specific collection adding more info, for Biodiversity Next , in Leiden 2019 . re: Alex Hardisty . Also see https://biss.pensoft.net/article/37033/ .

Jorrit - some download speed tests curl https://zenodo.org/record/3251134/files/preston-00.tar.gz  

on server in Germany: 

```shell
$ curl "https://zenodo.org/record/3251134/files/preston-01.tar.gz" > /dev/null  
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                 Dload  Upload   Total   Spent    Left  Speed 100  161M  100  161M    0     0  62.0M      0  0:00:02  0:00:02 --:--:-- 62.0M 
$ curl "https://zenodo.org/record/3251134/files/preston-02.tar.gz" > /dev/null  
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                 Dload  Upload   Total   Spent    Left  Speed 100  174M  100  174M    0     0  59.6M      0  0:00:02  0:00:02 --:--:-- 59.5M 
```

on server at UFL

```shell
curl "https://zenodo.org/record/3251134/files/preston-01.tar.gz" > /dev/null                                                                          
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                          Dload  Upload   Total   Spent    Left  Speed           100  161M  100  161M    0     0  1919k      0  0:01:26  0:01:26 --:--:-- 1713k

```

## Previous Notes

Icaro - I'd like to have all the data in a single location / checking whether our current cluster are able to handle the volume on data / we'll continue to have challenges to access mobilize the data / useful to work with practical examples / 

Michael - easier to understand the "preston" data structure / however, some work is needed to become more fluent in manipulating the data using the "preston" data structure / 

Icaro - important to remember where things are / some more practice is needed to become a little more fluent in accessing the data / sometimes hard to find examples of how to access or manipulate the data

Icaro - Graphs creation: https://github.com/bio-linker/change_tracker/blob/master/preston-amazon_graphs.ipynb / introduces a data graph (related terms like Spain, Denmark) and record graph (relating records to data graphs and each other) / likely signature terms are intuitively those that are included on the original label (e.g., scientific name, location, date)  
c61c2622391ae5b8fabe7003c3228934
4256fd83db9270d2236776bc4bd45e22

We've determined that the two datasets
2064  preston cat hash://sha256/4256fd83db9270d2236776bc4bd45e22b15235e0798ba59952f8ddd1f7fbe7b2 > newer.zip 2065  preston cat hash://sha256/c61c2622391ae5b8fabe7003c32289342a874d306724f7111e49b2a90d8be56c > older.zip 

contain the same occurrence records, but their archive hashes are different because of the ordering and some meta data changes. 

So, yes, there are duplicate records and now the question is: how we record / store the relationship between those duplicate record for downstream analysis?

Icaro - one way to capture the relationship is to calculate some unique id of the records, then create a list duplicate records.  

Michael - share an idea to related to word2vec. take a universe of unique words and predict which word we are looking at given the context using a neural network. Discussing https://skymind.ai/wiki/word2vec

Icaro - how are we going to feed the neural network (scale: dataset / all datasets / record ? ) . 

Michael - idea: learn what individual value of a field means, using this, we can use the numerical representation of the value:field, to compare value-field pairs across records numerically. 

Icaro - utilization of word2vec to completing or interrogating data - e.g., what are the similar/closest collectors?  what are the closest things related to a country? Link the biocollections to actual other types of resources like text corpora. We are able to link across disciplines, we can open a window of knowledge. 

Michael - build a basic graph of a toy dataset / build a node for each distinct terms and associate it to a record / similar to Icaro

Icaro - how to implement word2vec with preston-amazon dataset. 

Jorrit - one idea to capture / record a graph is to re-use the preston triple nquad thing:

<subj> <verb> <obj> . 

<node id> <assiociatedWith> <term> .

<hash://sha256/ae521...> <associatedWith> "Greece" .
<hash://sha256/bef21...> <associatedWith> "Greece" .
<hash://sha256/bef21...> <associatedWith> "Homo sapiens" .

Preston Archive -> "magic" ->       <hash://sha256/ae521...> <associatedWith> "Greece" .

    <hash://sha256/bef21...> <associatedWith> "Greece" .<hash://sha256/bef21...> <associatedWith> "Homo sapiens" .


Preston Archive -> "magic" ->       <node id 1> <dwc:locale> "Greece" .

    <node id 2> <dwc:locale> "Greece" .

    <node id 3> <dwc:scientificName> "Homo sapiens" .


Michael - first step: convert Preston to Parquet . 

Icaro - why not use the https://github.com/bio-guoda/preston-amazon to start, it has .parquet files. 

Jorrit - https://github.com/bio-guoda/preston-scripts https://github.com/bio-guoda/idigbio-spark

## Previous Notes 

Michael - contacted collections manager related to the duplicate specimen, here are the replies:
 
From: Kirstin Phillips <xxxx@musnaz.org> 
Sent: Tuesday, June 4, 2019 12:39 PM
To: Elliott,Michael J <xxxx@ufl.edu>; xxxx@asu.edu
Cc: xxxx@nau.edu; xxxx@nau.edu
Subject: RE: Duplicate Records
 
Hi Michael,
The records that are in the General Observations generally do not have physical specimens associated with them, but the data is entered there to make transferring the data between institutions easier. In this instance, Rink made two collections of the same occurrence and distributed them to the two different institutions (ASC and MNA) (#1 below) and recorded the data first in General Observations. This is clear to me, so I don’t know that extra metadata is needed, but I use the database all the time. 
 
The issue that we have is if one specimen is annotated, there isn’t a built-in automated way to let the other institution know that the collection has been annotated. 
 
- Kirstin
 
--
Kirstin Olmon Phillips
Botany Collections Manager
Museum of Northern Arizona
3101 N. Fort Valley Road
Flagstaff, AZ 86001
928-774-5211 ext. 216
xxxx@musnaz.org
 
 
 
From: Elliott,Michael J <xxxx@ufl.edu> 
Sent: Monday, June 03, 2019 3:48 PM
To: xxxx@asu.edu
Cc: xxxx@nau.edu; xxxx@nau.edu; Kirstin Phillips <xxxx@musnaz.org>
Subject: Duplicate Records
 
Hello,
 
My name is Michael, I'm with the ACIS lab at the University of Florida. Our current work includes identifying duplicate specimen occurrence records.
 
SEINet lists three records (linked below) as "duplicates" of each other. I'm wondering what the definition of duplicate is here:
1) Different physical specimens of the same occurrence that were distributed to different institutions
2) Different digital records for the same physical specimen
 
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7254368
 
In the case of duplicate records referring to different physical specimens (case 1), would there be specific metadata that would make it clear?
 
Thank you,
 
Michael Elliott
Graduate Research Assistant
ACIS Lab, University of Florida

-------

Another reply
 
From: Edward Gilbert <xxxx@asu.edu> 
Sent: Tuesday, June 4, 2019 1:05 PM
To: Kirstin Phillips <xxxx@musnaz.org>; Elliott,Michael J <xxxx@ufl.edu>
Cc: xxxx@nau.edu; xxxx@nau.edu
Subject: RE: Duplicate Records
 
Hi Michael,
 
Of the 3 occurrences, the two below reference separate specimens from the same collection event. These are “specimen duplicates”. Even though they reference the same collection/occurrence, they will differ in assigned catalog numbers, occurrenceID GUIDs, recordID, and annotation histories. 
 
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287
 
The third occurrence is not referencing a specimen, but rather the original observation made by the collector, which resulted in the two specimens. This observation is maintained as a place holder for the collector, and differs in occurrenceID GUID and recordID. It also offers an opportunity to link the original field image, which gets linked to the specimens via the duplicate cluster linkages. 
 
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7254368
 
-Ed Gilbert (SEINet admin)
 
 
From: Elliott,Michael J <xxxxx@ufl.edu> 
Sent: Monday, June 03, 2019 3:48 PM
To: seinetadmin@asu.edu
Cc: xxxx@nau.edu; xxxx@nau.edu; Kirstin Phillips <xxxx@musnaz.org>
Subject: Duplicate Records
 
Hello,
 
My name is Michael, I'm with the ACIS lab at the University of Florida. Our current work includes identifying duplicate specimen occurrence records.
 
SEINet lists three records (linked below) as "duplicates" of each other. I'm wondering what the definition of duplicate is here:
1) Different physical specimens of the same occurrence that were distributed to different institutions
2) Different digital records for the same physical specimen
 
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287
http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7254368
 
In the case of duplicate records referring to different physical specimens (case 1), would there be specific metadata that would make it clear?
 
Thank you,
 
Michael Elliott
Graduate Research Assistant
ACIS Lab, University of Florida

----

Icaro - suggests to figure out how common the patterns of duplication is. 

Icaro - shares his work published at https://github.com/bio-linker/change_tracker/blob/master/sc_name_graph.ipynb . Using a graph visualization for a large dataset is a challenge. Graph visualization becomes more pragmatic when relevant sub-selections of a graph are made. 

Jorrit - existing network analysis tools ~ cytoscape, gephi Also see https://github.com/jhpoelen/eol-globi-data/wiki/Network-Analysis-and-Visualization-Software . 

Jose - interested in combination of machine and human intelligence. The topic of duplicates quickly reveals that is it really hard to tell records apart. To validate things that are done mechanistically. We need a way to get humans to traverse the mechanistically linked graphs between records (identical / duplicates). If we have a way to quickly validate the graph and capture the outcomes. For freshdata use-case, a useful addition would be to visually represent what has changed. This might allow the person to sift through relevant changes quickly.

Icaro - here we are comparing indivual records ~ at the end we can create similarily of one record to the other ~ a list of candidate duplicates. Using a combination of several fields, we can (potentially) make a pragmatic metric for similarity/duplicates, not just based on a single field.

Icaro - HDFS outage ~ name nodes mesos01 and mesos02 were full ~ out of disk capacity. I restarted all the nodes. After waiting for a while, things stabilized. Problem - not quite sure how to prevent this from happening. Ideas - cleanup temporary space? Not clear what files caused the disk space outage. 

## Previous Notes

Michael - shares some questions about the Zhang et al. 2018 
Jose - about Zhang et al. 2018 - wonder how the datasets used in the study related to the datasets that we used. Assumption is that computational complexity is too high. In many situations, we may not have to deal with the datasets in their entirety. In the case of iDigBio - initially we may have some duplicates, once you have the number of records. Say we have a dataset with a million records, run an algorithm to find 100 duplicates, then we end up with (million - 100) records. After calculating the initial deduplicated dataset, determining whether new records are duplicates can be calculated more efficiently. 
Jorrit - the first step to detect duplicates of millions of records is likely to experimentation and re-processing. Two use cases can be distinguished - (a) the creation of a full/big de-duplicated corpus (b) check for duplicated of a relatively small set of records against de-duplicated corpus . 
Jose - if we have some graph-based representation of the datasets. [...]
Jose - regarding the HDFS / infrastructure - analyze the problem first, do some investigation.
Icaro - Previous times I restarted services / machine to fix the nodes. What is the cost of having the infrastructure in the cloud? Suggests to set alarms, better management tools. Cloudera cluster might provide tools. 
Michael - thinking of using location only subrecords to link records by location / thinking in terms of many layered graphs (e.g., location-based graphs, taxonomic name-based graphs). Consider the scalability of existing libraries when selecting data workflow components. 

Icaro - visualize the dataset graph network to help better understand it -  

Jorrit - shows a prototype on how to stream biodiversity datasets graph into node javascripts

#! /usr/bin/env node const request = require('request'); 
const N3 = require('n3');  
const parser = new N3.Parser();  
const rdfStream = request('https://deeplinker.bio/af8f9ed321d9c403617f54a96e3217adc918970fbbfe8b8715359669f4890b63');  parser.parse(rdfStream, console.log); 

Jorrit - https://d3js.org is used often to visualize graphs. 

Michael - found that SEINet (dataset) marked the two data records as duplicates. Relates to  https://www.idigbio.org/portal/records/a41c5580-1208-48da-8c78-f20df02993d7 https://www.idigbio.org/portal/records/56938e5c-8cc7-4bf7-887e-511c09b2c50f   . See e.g., http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724 .

Jose - Is is a duplicate record or a duplicate specimen? Let us sit down with someone from iDigBio. 

Jorrit - made some improvements in processing dwca in the preston graph , see https://github.com/bio-guoda/idigbio-spark/blob/cf01c0e1e0634d8108a89987d9a9a519cd1bd1ba/src/main/scala/bio/guoda/preston/spark/PrestonUtil.scala#L266 . 

## Past notes 

Icaro - iDigBio engineering (Nicolas et al.) confirmed that iDigBio data in guoda HDFS is not part of a backup strategy. 

Icaro - I find the Peter Christen workshop records useful - Peter Christen: Session 1 - Record Linkage Workshop at the ADRC-Scotland, 13 July 2015 https://www.youtube.com/watch?v=DyGonV7A_EY 

Icaro - check reason of the HDFS outage 

Jorrit - sync-ed preston.guoda.bio GBIF/iDigBio/BioCASE observatory with guoda HDFS . Took about 5-6 days. Use script at https://gist.github.com/jhpoelen/f0213d6bbbf3af3d8484e2ef6d6a8b81 with a new feature of preston to stream content straight into hdfs via https get requests. 

Icaro - about data up-to-date-ness ~ 3 months old data is ok. 

Icaro - ideas about duplicate detection in https://github.com/bio-linker/change_tracker/blob/1a334d1f55baaf1361cfa268f16ab2ea52f99ea4/GraphCreation.txt . 

## Previous Notes

Jose - on 16 May 2019 Michael will present on Zhang et al. Probabilistic Signatures 1p/3p

Jorrit - would like to join, please share 

Jose - expecting NSF to request a report - need to think about what we'd like to share. ETA ~ June / July. Icaro to share the questions. 

Jose - from local meeting yesterday - review open items - and status update icaro / michael 

Icaro - Nicolas about backup - they need to review the backup strategy. There's two new members in the iDigBio team and they are revisiting the backup strategy. 

Jose - suspects that HDFS is not used for the iDigBio backup strategy. 

Michael - https://www.idigbio.org/portal/records/a41c5580-1208-48da-8c78-f20df02993d7 https://www.idigbio.org/portal/records/56938e5c-8cc7-4bf7-887e-511c09b2c50f  Question - is this a duplicate record or an example of two specimen that physically exists in two separate collections? Found the duplicates by using the idigbio search pages using specific species name and same collection date. 

Jose - find a way to detect duplicate candidates + a way to confirm 

Icaro - Spark GraphX - mount the amazon-preston dataset - how are we going to use the graph? What are the vertices? Do we lose the notion of a record when we move into a graph? E.g., specific scientific name is a node in a graph, when a name is repeated, how do we know that the scientific name is shared across records. How are we going to detect the duplicates? At the moment of creating the graph? Do you have to regenerate the graph on a new duplicate detection method? How to prune or avoid cross-reference all the records?  We could use a limited number of connections, e.g., 10 most similar values, to reduce complexities. We need to keep different graphs: a similarity (inferred connection) graphs, a graph of records with known connections? Basic question - do we need a graph to link records, or can we use a more traditional relational scheme? 

Jorrit - talks a bit about an implementation of Zhang et al. 2018 see https://github.com/bio-guoda/idigbio-spark/blob/4fee3f40e8a914c1469c4aa5f6905976cf8b9f4e/src/test/scala/bio/guoda/preston/spark/ProbabilisticSignatures.scala  .


## Previous Notes

Anne - chair of RDA research data alliance working group / we have to come up with recommendations re: attribution meta-data standard / ORCID would be a participant in "blood hound" pilot to try out getting specimen to show up in ORCID profiles / we need identifiers for people and specimens / working with VIVO to add identifiers for activities / working with DwC structures / big problem: *specimen* identifiers / I hope to re-use a method that does not rely on unique specimen identifiers necessarily / 

Jose - how do specimen records identifiers come in? 

Anne - pilot focuses on specimen identifiers, but also relates to activities related to specimen . 

Icaro - main topic is: how to integrate humans and machines to extract information in biological collections. Generate methods that intelligent so that they can ask humans/experts only when needed. EAGER project has relationship with this ~ data science applied to 

Michael - find relationships across records in iDigBio / GBIF to build a graph. Duplicate records specimen. Getting out of this meeting: clearly defined use cases. 

Jorrit - suggests to defined use case and figure out . 

Anne - I wrote down the use case @ https://github.com/bio-linker/organization/wiki/Including-specimen-collection-based-metrics-on-a-professional-profile - might be related to deduplication of records use case -https://docs.google.com/document/d/11ikZN5hGFqqaCdElaqP-K-_xHaLn6SftBHzaWUTKIH4/edit# . Shared activities on a given entity. 

Jose - is there any notion of versioning regarding the entity? From a curation perspective: is the curator of the specimen has an opportunity to change some properties of the specimen, what happens?

Anne - would need more input from collections / curation communities . Transforming an object : transform specimen 1 into specimen 2 as modeled by Prov . Or use an activity to defined an action performed on a specimen. 

Jose - how to capture the case where things are related and/or change without having explicit documentation of activities or transformations of specimen and their records?  

Anne - most data sources have their own identifiers / but they might get messy when aggregators try to incorporate different identification schemes from different sources.

Jose - you mentioned some early adopters? Who are they?

Anne - Providers: "bloodhound" (https://bloodhound-tracker.net) /  Peter Cornwell Data Futures (annotation lists/ collections) / ORCID . Trying to get the pilot worked out before TDWG 2019 . 

Jose - what is the uptake of ORCID in the biocollection community? 

Anne - not sure. . .

Jose - use case included the creation of a specification. Do you imagine each researcher have a repository of curated entities, agents and their activities? 

Anne - whatever software systems that folks are using will keep this information. Many already do, but are not exporting it yet. We are talking to Specify, Arctos, Taxonworks, Symbiota to export this data . Datasets not managed by these software systems, you can keep records in tabular form. 

Jose - the responsibility in keeping track of the activities related to specimen responsibility lies with the curator of the entity. Somehow, aggregators would be able to extract this. A possible question that would be asked is: how can I link my original specimen to derived record that are no longer linked to the original? 

Anne - Collectors and institutions would like to know how their specimens are being used. 

Jose - what is attribution meta-data? 

Anne - Attribution metrics vs usage metrics. Our use case concerns attribution metrics. Other group in RDA is working on provenance.

Jose -  main data integration use case: Resolve entities where identifiers are not readily available. 

Icaro - different institutions assign different identifiers to the same specimen. 

Anne - most folks are throwing up their hands on that problem - another example of the social problem related to unique identifiers. 

Jose - to make the problem actionably - it would be useful to have actual data to work with. How can we access "realistic" data? How can we generate a dataset that mimicks the absense of identifers in actual data. The idigbio and gbif networks work with providers to ensure that minimun identifiers requirements are met. A common problem - different identifiers are assigned to a specific specimen. 

Anne - we'll keep you informed about how the pilot goes. We won't need the entity resolution w/o unique identification.

Jose - feel free to ask questions whenever you'd like. Happy to keep you posted.

<Anne, Jose leave>

Icaro - many records have to few identifying information to reliably detect duplicates. We may need to go back to institutions with these records. 

Jorrit - relates to definition of signatures in Zhang et al. 2018 Scalable Entity Resolution Using Probabilistic Signatures on Parallel Databases . 

Michael - important to calculate the specificity as well as the similarly.

Jorrit - related to recall (able to find what you are looking for) and precision (how good it your detection / linkage/ similarity) . 

Icaro - re: recall / precision - visually label records

Michael - building a ground truth system - how to build a test set?

Icaro - most of the darwin core term are not verbatim, how to get the verbatim data? 

Jorrit - Preston does not used processed data, but goes straight to the original data.

gbif/idigbio do roughly three things:
1. keeps a registry of RSS feeds or datasets to that point to the host institutions data endpoints (e.g., phonebook)
2. keeps a giant aggregate "enhanced" or "annotated" dataset of all data for ease of discovery
3. maintains a portal with all sorts of fancy web ui / searches

Preston only use 1. when crawling. GBIF / iDigBio networks to regularly check-update data endpoint.

Icaro - many records do not have a link (e.g., a url you can click on in a web browser). Some specimen do not have an image. Proposes to implement a process to capture all the different cases of entity resolution: the ones that we know how to handle automatically, and the ones that humans are needed to clarify.

Michael - next step - get duplicate data to evaluate similarly metrics / I'll be busy until meeting start of May. 
https://github.com/bio-linker/change_tracker/blob/master/similarity_analysis.ipynb

Icaro - shares results on levenshtein and jaccard similarity . I'd like to think about how to generate a graph based on the similarly measures. I'd like to have a way to be able to graph navigate visually or programatically. With this you can better enable humans to make connections / suggestions. Next step - experiment with visualization of similarly. 

Jorrit - spark has some levenshtein implementation -  http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.sql.functions$@levenshtein(l:org.apache.spark.sql.Column,r:org.apache.spark.sql.Column):org.apache.spark.sql.Column

Icaro - shared that he was able to use WordNet with a custom vocabulary (incl. abbreviations / synonyms) to allow for query expansion by including synonyms of search terms. 

## Previous Notes

- Icaro backup strategy is still ongoing.  
- Michael about distance metrics - notes not yet available online . Used the SequenceMatcher algorithm (https://docs.python.org/2/library/difflib.html) from the difflib library to compare fields between two records. To compare two different records, we need an algorithm for aggregating the calculated similaries of each pair of fields in the records. For now I'm using a simple average. Need to find actual duplicate records to evaluate the algorithm's effectiveness. The SequenceMatcher deals with typos and reordered words well.
- Icaro - about distance metrics and discusses his notes at https://github.com/bio-linker/change_tracker/blob/master/sim_metrics.ipynb . mentions also probabilistic databases https://en.wikipedia.org/wiki/Probabilistic_database . We need to have a place to put these kinds of record relations once we compute them, see comments in the jupyter notebook for details. Need different comparison methods depending on field type. The notebook includes examples of scientific name that are highly similar. Claims that the technical side is not a problem - I need to figure out how to find a useful representation to satisfy one or more of our use cases.
- Jose - if you have a similary graph, the complexity of inserting a node should be relatively low. Overall question - how to update the similary graph when new data comes in? Thought: lets postulate that there will always be dirty data, always be duplicates and some researcher would be interested asking from a dataset: give me all the records that are exactly like "this" or have certain degree of similarity. Records that are relevant in some way. Then, the system would be able to say: here are the records with the exactly the same and also there are the records that a similar. Tool to directly support querying dirty data.
- Jose suggests to review the Zhang et al. 2018. Scalable Entity Resolution Using Probabilistic Signatures on Parallel Databases. https://arxiv.org/pdf/1712.09691.pdf and http://users.cecs.anu.edu.au/~Peter.Christen/ - 2012. [book]. Data Matching - Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection . https://www.springer.com/us/book/9783642311635 . 



Icaro - in discussion with Nicolas / Jose regarding expanding of the HDFS cluster. Nicolas is going to double check the specs. After that (hopefully) Jose will sign off on the purchase order. Node 11 still has malfunctioning harddisk, needs replacing. 

Michael - setup a spark/ scala / jupyter notebook in amazon cloud

Icaro - creation of network map has been discussed with Nicolas and "new" admin Ron Canepa . 

Jose - how would we contribute to Fresh Data?

Jorrit - processing algorithm Fresh Data reside in https://github.com/bio-guoda/idigbio-spark / guoda computer cluster is used to do the actual execution of the algorithm. 

Jose - Prefer no to be get too much into the details of operating Fresh Data. Focus on methods and algorithms rather than maintaining the Fresh Data prototype. Perhaps we can focus on a specific instance of FreshData's use, .e.g., one instanceof "detect notifications of new occurrence records for specific trait (e.g., body size), taxonomic name strings, geospatial domain, by data source /collection to update checklists, notify publishers of data use." Is it possible to characterize such a case, i.e. what datasets to use, how they are stored/accessed, how they could (alternatively) be used/stored/accessed for more efficient change detection and notification, what is/are to be detected,  etc. ?

Icaro - I've been able to read parquet files, but haven't yet tried a big collection of parquet files in the hdfs cluster

Michael - the content that Icaro added to the preston intro makes the existing diagram easier to understand.

Icaro - I know how to calculate sha256 hashes in spark / dataframes / parquet - but need to come up with the algorithm / method in which the calculation is used to some meaningful performance analysis.

Icaro - has access to all the servers

Jose - I'll ask Matt or contact administrative assistent  about deeplinker.bio guoda.bio .

Jose - what is the spec for the preston data observatory. Suggest to create a new server rather than dig up the old one. 

Jorrit - currently, it runs on a 16GB mem / quad core /  1.5 TB raid disk + unlimited bandwidth. It runs ubuntu 18.04 LTS  oracle java sdk 8, with a vanilla nginx web server to service the deeplinker.bio content from disk.  Periodically runs preston to . An image exists for the preston crawling part, see github.com/bio-guoda/preston/releases .

Michael - shares https://github.com/bio-linker/organization/wiki/Duplicate-Detection-Definitions . 

Icaro - we are trying to detect duplicate records. These duplicate records might point to duplicate specimen. 

Jose - suggest to expand duplicate tracker points with specific real-life examples. E.g., (1) two literally identical records, (2) two records that are duplicates but are not literally identical (like different versions of a single record), (3) duplicate records that contains overlapping information where one might contain a subset of the other.

Jose - discussed using distance metrics (e.g., records with same scientific name, records with another field) - similarity could be distance between a graph or path between in a graph. This similarity metric would be a gradual metric [0..1] rather than {0,1} (same of not same). 

Jose - is it worth detecting literal duplicates? Examples - compare individual field between two records instead of concatenating values of fields as an unstructured strings. In the process of detecting duplicates might be efficient with specific fields rather than all the fields. 

Icaro - share his analysis via https://github.com/bio-linker/change_tracker/blob/master/terms_uniqueness.ipynb - improve way to calculate / show duplicate records / showing which fields are different / experiment with levenstein distance with similarity ~ (1 - normalized levenstein distance) ~ 

Michael - interested in looking at machine algorithms to detect which fields are useful for detecting . For instance, take 200 different fields, turn values into numbers, feed into neural network, and train neural network to determine which specimen the record references

Icaro - sometimes it is difficult to decided whether records are duplicates. Can we involve humans to help decide whether the records are duplicates?

Michael - with a confidence estimate you can measure whether a processing step / method will increase or decrease quality of detecting duplicates. 

Jorrit - will invest time into reading up on methods to detect duplicates. 

Icaro - take Jose's examples 1-3 and show real-life data examples. 


## Previous Notes

Jose - catch up / share comments

Icaro - looked at jupyter notebook / some sha256 hashes coding / detect repetition by duplicate sha256 hashes / see https://github.com/bio-linker/change_tracker/blob/77bab673a42e0f9d72b3aa85d6980201f8993fc8/sha256_fields.ipynb / questions - if two records have the same values, are they the same specimen? how to identify identical records without relying on specific identifiers ? These questions connect to our "Fresh Data" use case. 

Jose - helps one track changes on the same record. Consider curiosity questions like: Can we have two records that have different triplets/occurrenceIDs, but are exactly are derived from the same specimen? Or another questions: what is the degree of similarily across all the records? For instance, is there a way to add a second term to a triplet (e.g., name of collector, scientific name) to make the uniqueness of the triplet more robust. What is the definition of identical records? 

Jose - re: degree of similarity - consider an list of hashes for each record that are generated from permutation of field values (e.g., hash using only single field value + hash using two field values . . .) . To establish a more continuous of degree of similarity (e.g., yes/no vs. 0.8 similar) 

Michael - from Nicky Nickolsen et al. we know that contributor names  / scientific names are formatted differently. So, more processing is needed (e.g., entity resolution) is needed. A question - When do we look for the duplicates? 

Jorrit - mentioned MinHash as an alternative to calculate a more continuous degree of similarly.  

Icaro - we need to test our approaches on big scales as we consider similarly algorithm. 

Jorrit - can we define our (sub) goal as finding a suitable similarity algorithm.

Icaro - we need a way to identify one record from the other. 

Jose - suggests to go through the basics of identifiers - unique, immutable and not re-used. Find ways to detect combination of fields that satisfies the properties of identifiers. First compare similar things, then, proceed to find records that talk about similar topics (e.g, record A and record B both discuss Homo sapiens). 

Jorrit - duplicate records are highly similar records. 

Icaro - what are the fundamental terms rather than using "record". Creating identifier to calculate duplicates to see whether records overlap. 

Michael - should we even consider duplicate resolution or identifier generation.

Icaro - next steps - experiment with calculating the uniqueness of indivuals fields as well as uniqueness of combinations of individual fields (first with small dataset, then increase dataset size). Systematic way to detect individual fields, or combination of them fields, that have properties of identifiers. 

Michael - different kinds of records might have different kinds of useful combinations of fields that have properties of identifiers. For instance, dataset A might not have fields that data B uses to for identification purposes. Developed identification methods are/ maybe context specific. 

Icaro - if instutitions follow darwin core specifications, then they have to format values in specific ways (e.g., contributor string specification). iDigBio runs a process to normalize terms to "standardize" field values. 

Jorrit - Should we integrate these field value normalization algorithms into our analysis?

Jorrit - Open question: should we consider aggregated / annotated datasets (e.g., pre-processed iDigBio/GBIF datasets) as well as source data sets?

Michael - am going to look at Fresh Data use case / write up section on definitions 

Icaro - continuing to work on the hardware specs / purchasing and work with vendor to check compatibility. 

Gil et. al 2018. Use of globally unique identifiers (GUIDs) to link herbarium specimen records to physical specimens. https://doi.org/10.1002/aps3.1027

Icaro - about HDFS sizing - https://github.com/bio-linker/change_tracker . https://github.com/bio-linker/change_tracker/commit/56910dd19ae8541d47149ba04b8bde5fcac4f69e#diff-65fe84d6d428a13025b726e1c7372f1d document that includes information about the setup . Conservative sizing estimates (double data) for next two years, ~17 TB of storage needed. Suggesting to look at cloudera or other distributions to make administration easier and more visual. 

Jorrit - suggested consider mesosphere as well as cloudera.  

Icaro - are still working on making it easier to maintain the cluster without having to wait for Nicolas. Prefer to do things independently. 

Michael - regarding duplicate detection - two phases to detect duplicates: first, compare all the records with a little data as possible, fast, but might include false positives. Second phase would be slower, but more accurate: only true positives. Having a distance metric associated to records hashes, so that you can sort by distance metric to discover similar records (nearest neighbor instead of cross-join). Raw data vs feature extraction based distance metric. Helps have homogenous data formats. Experimentation with data is needed to select distance metric. Currently busy with setting up a spark system and getting access to data. 

Icaro - collections are usually divided into separate fields (e.g., entomology, zoology), perhaps we can use that our advantage.

Michael - good idea to generalizability - best to have an algorithm detect fields that indicate . Perhaps think of ways to implement human-machine interaction so that a machine-learning algorithm can aks for human intuition to guide training and classification specifically for duplicate detection.

Jorrit - did a walkthrough of using spark in combination with preston - 

here's a history of the spark-shell commands - 

```
val someData = spark.read.parquet("data-processed/22/0f/220f6dd60ceba458c9b942e205675773d336ab3b0227e3fc04e7c854c85811ad/core.parquet")  someData.printSchema 
someData.select("`http://rs.tdwg.org/dwc/terms/kingdom`")  someData.select("`http://rs.tdwg.org/dwc/terms/kingdom`").distinct 
val uniqueKingdoms = someData.select("`http://rs.tdwg.org/dwc/terms/kingdom`").distinct
uniqueKingdoms.show(10)
val allData = spark.read.parquet("data-processed/*/*/*/core.parquet") 
allData.count 
val allData = spark.read.option("mergeSchema", "true").parquet("data-processed/*/*/*/core.parquet")
val mergedData = spark.read.option("mergeSchema", "true").parquet("data-processed/*/*/*/core.parquet") 
val allData = spark.read.parquet("data-processed/*/*/*/core.parquet")  mergedData.select("`http://rs.tdwg.org/dwc/terms/kingdom`") mergedData.select("`http://rs.tdwg.org/dwc/terms/kingdom`").distinct.show(10)  mergedData.write.parquet("core2.parquet") 
:quit  
:history
```



## Previous Notes 
Icaro - Nicolas located nodes 7-11 . Harddisk needs replacing. Need to reconsider configuration of the worker nodes and HDFS / distributed storage. 

Jorrit - suggest to turn off misbehaving node 9. 

Icaro - we should begin to the process in creating spec for storage and compute. Use the growth curve based on previous analysis for the next two years. Storage should be at least 40% free. 

Jorrit - the preston archive at https://preston.guoda.bio . 

Jorrit - added some more data to https://github.com/bio-guoda/preston-amazon . 

Jorrit - how to best format our data for analysis? example of how to select many files in spark https://github.com/bio-guoda/idigbio-spark/blob/a79e7377899a682d1cd5db5501572476b4bc1e5a/src/test/scala/bio/guoda/preston/spark/PrestonUtil.scala#L100 

Jorrit - to load many files in spark, you can do stuff like:

val df = spark.read.parquet.load("data/*/ab/*")

occurrence.txt
occurrence.tsv
occurrence.tab (names + locations + time etc)
taxa.tsv (names only)
meta.xml references the other files

Jorrit - how to make the preston data more easy to access? 

Icaro - in order to get started, we need a single file with data in it. Later, we can use fancy spark features  / code to do schema merging on all the files. We need to have a single, unified view on all the data. 

Michael - suggest to order the columns by alphabetical order when multiple columns are used. Two levels of search to detect uniqueness of records - a cheap and more expensive. Cheap: prioritize the ones that we expect to be more unique (e.g., record number, collector id). Promising columns can be selected using some statistic. 

Michael, PhD student for Jose - is interested in applying biodiversity data. Being able to make a program/system to detect relationships between datasets. 
Icaro - PhD student for Jose - HuManE project put together human and machine to extract information. Combining machine learning + crowd sourcing. 
Jen - beneficiary of GUODA, use case: connect people with new occurrence data of interest. For instance, notify me of new records related to grasshopper species appearing in Idaho. Another use case: monitor invader detectors, urban early detection, ports of entry, interested in coordinating monitoring newly introduced species. Prototype involved Washington DC area monitoring. Users in general - they all have their own needs, and have data sources in mind. They bring (smallish) data of interest from known entities, e.g., state offices, local non-profits, academic labs . 
Jose - in trying to detect new occurrences, what was the approach used? e.g., new data that was added to existing datasets, or look at changes in the existing versions of the datasets. 
Jen - datasets were added and update on irregular schedules and delta's were calculated. The notification would be triggered that includes any newly detected records that matched their queries. 
Jen - best parts were discovering of new use cases and new datasets when interesting with users. for instance, SciStarter wanted to show data needs to their citiizen science communities by publishing the *queries of interest* as well as the data. Use research queries to connect researchers with citizen scientists. Not only notification of new records, but also notification on queries including records from a specific data source --> data use notification. Citizen science community was quite to show data use to justify their project. Not just limited to citizen scientists. 
Jen - two general areas that were challenging - you have to have enough people looking for data/users to engage in story telling, user interactions: medium to long term goal to allow for this to happen. Another part: technology is hard enough to keep running over a long period of time. 
Jen - based on similar experiences - I'd start on a smaller scale, smaller datasets. The most successful use cases would not have needed GBIF / iDigBio, reducing the dataset from ~1B to 10M. 
Jose - interested in matters related to identifiers. Where there issues with re: identifiers ?
Jen - internal problem involved detecting unique records. 
Jorrit - DwCA - occurrenceId were used as a way to internally detect new records.
Jen - Taxonomic names - any project that aggregates occurrence records has the issue with taxonomic names. Some providers re-use taxonomic identifiers or have other ways to reconsiliate taxonomic names and ids. Taxa are more fluid that occurrence records. No clear taxonomic identification solution/scheme exists. 
Jose - we are interested in relating, of find relationships between, records even though no clear, or no, identifiers exist. Intuitively, relating records without identifiers make sense, and we are finding use cases will help us make this computable and concrete. Show relevance as well as provide insights on replacing/using/dealing with identifiers.
Jen - did you look at Nicky Nickelson's work on following the 'human' contributors to records. Another use case: place names (aka place names, locality)
Jorrit - project GeoLocate deals with locality -> coordinate problem. 
Jen - "cyborg" workflow with having machines asking humans for help make sense
Jose - having a record

Icaro - checked the fresh data site - little confusing - 

Icaro - cannot run queries on the cluster, contacted Nicolas about it. 

Icaro - checked the sha256 hash libraries - easy to use the library. I want to try with the "real" data. Need access to representative dataset . Checked Nicky's paper : what is the criteria they used to detect duplicates: collector, eventDate, recordNumber that the collector assigned. They selected the data that had all these fields defined, leaving all those without collector, eventData, recordNumber. So, the deduplication method does not work generally. Similar to the idea selecting some fields to help generate a unique identifier. An idea would be to experiment with which fields would unique identity specific records. Nicky paper - definition duplicate is related to the specimen sampled in the field, not the record. 

Michael - looked into the use cases, GUODA, no roadblock . 

Icaro - I like working with TSV files - easy to import into Python data frames. 

Jorrit - create sub-set of data

Michael - with sample data I can get familiar with data and processing technique. 

Icaco - with sample data I can create a python script to create hashes from several fields. Check which fields are the best indicators of uniqueness. 




