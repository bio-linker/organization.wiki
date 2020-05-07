previous notes https://github.com/bio-linker/organization/wiki/2020-04-30-Call-Notes

## Date / Time 
6 May 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" - pending Deb's comments / input
1. Code Potluck (you bring the code, we bring the data)
1. brainstorm about paper that discusses the robustness of applying similarity hashes on combination with sha256 hashes and text extractors like Apache Tika . 
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
1. Pensoft / Plazi (Jorrit) 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
1. Plan conference agenda, abstract submission and attendance

    * virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 

    * (pending) virtual SPHC (June 2020) 

1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions (related by the SPNHC) 
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference)
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing) 
1. Discuss follow-up grant opportunities

## Action Items
1. (Michael, ongoing) - (paper #1) regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records
1. (Michael, done) - schedule hack-a-thon for approx. 2nd week of May
1. (Michael, pending) - write recipe to generate elastic search index from preston observatory (add version numbers)
1. (Jorrit, ongoing) - try to produce results reported in https://github.com/bio-linker/preston-content-indexer 
1. (Michael, ongoing) Make edits (text and figures)
1. (Michael, ongoing) Draft a response letter

## Notes

Michael - working on regenerating figures . 

Jose - re: paper #2 - SPNHC update - no reply from SPNHC after notifying them that we are interested in doing it remotely. Pending.

Jose - NSF - we need to write a annual report for our existing grant, so we might take this as an opportunity to share ideas for follow-up grant. 

Jorrit - what is need to help NSF inform of our case for renewal / new grant?

Jose - we'll submit a annual report along with another document (2-pager) with outline of future work,  ask for who to contact for feedback/next steps and what programs would be suitable for this. 

Jorrit - how can we make sure that we write a compelling two pager? 

Jose - am leaning toward the digital "object" / specimen architecture. Suffice to say: we need to be in a position to contribute to that / CNRI  (~ doi folks; https://www.cnri.reston.va.us/) is in the running collaborate with iDigBio / GBIF. End goal - preserve the biodiversity knowledge graph. Operations done on the object need to be considered. I'll start drafting the 2 pager and share, hopefully by next week.

Jose - can you share a pdf file for review with the edits

Michael - latest PDF at https://github.com/jhpoelen/elliott2019/blob/master/Elliott2019.pdf . I've addressed every point.  https://github.com/jhpoelen/elliott2019/blob/master/feedback-response.txt for feedback .

Michael - we need to republish datasets used in the updated figures. 

Jorrit - working on a TLSH Java port, writing unit tests. Observed that implementation is similar to SHA-256, in that it's very stream-oriented

Jorrit - found Tika (https://tika.apache.org/) -- converts almost any data format (as a byte stream) to text

Jose - Easy paper for Digital Data would be one that shows the robustness of the approach (use of similarity hashes + text extractors e.g. Tika + SHA hashes); think of how can we present it in a generalized way. Brainstorming session required

Jorrit - we might use the Code Potluck(tm) to jumpstart the brainstorming session

Jose - let's give it a name, especially for NSF report

Jorrit - existential crisis -- how do you tie processed statements to the reprocess activity

Jorrit - maybe we can "import" statements by erasing the original graph name and assigning a new one. application - create a program that takes a stream of quads and produces a stream of TLSH content hashes; the "program" is the thing that describes the process, using content transformed by Tika. Maybe we should track a new Tika-processed content and link it to the original SHA hash

Two new processors
1. Tika text extractor
2. Similarity hash calculator

Included in Preston (for convenience)


