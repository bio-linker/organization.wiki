previous notes https://github.com/bio-linker/organization/wiki/2020-05-14-Call-Notes

## Date / Time 
18 May 2020 14:00 EST (Thu) 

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

Michael - before discussing open comments, I'd like to share notes on what it is we are tracking?

iDigBio:
- iDigBio’s publisher registry is at https://search.idigbio.org/v2/search/publishers
- which contains publisher links to dataset registries, e.g. https://bryophyteportal.org/portal/webservices/dwc/rss.xml
- which contains publisher links to datasets, e.g. http://bryophyteportal.org/portal/content/dwca/ALA_DwC-A.zip (this is what we use in our figures)
- also includes EMLs if provided

GBIF:
- GBIF's dataset registry is at https://api.gbif.org/v1/dataset (<--- paging is needed to go through all the GBIF registered datasets)
- which contains publisher links to datasets, e.g. http://tb.plazi.org/GgServer/dwca/FFFCF15BFFBB6130B60FFFFFFF9CFF83.zip (this is what we use in our figures)
- also includes EMLs URLs 

BHL:
- BHL's dataset registry is at https://www.biodiversitylibrary.org/data/item.txt
- which contains Internet Archive links to datasets, e.g. https://archive.org/download/mobot31753000025640/mobot31753000025640_djvu.txt (this is what we use in our figures)

DataONE:
- DataONE provides an API to find object IDs, e.g. <http://cn.dataone.org/cn/v2/query/solr/?q=formatId:eml*+AND+-obsoletedBy:*&fl=identifier,dataUrl&wt=json&start=0&rows=100>
- which contains DataONE links to object metadata, e.g. <https://cn.dataone.org/cn/v2/resolve/https%3A%2F%2Fpasta.lternet.edu%2Fpackage%2Fmetadata%2Feml%2Fknb-lter-ntl%2F351%2F3> (this is what we use in our figures)

- Example 1: https://cn.dataone.org/cn/v2/object/https:%2F%2Fpasta.lternet.edu%2Fpackage%2Fmetadata%2Feml%2Fknb-lter-ntl%2F351%2F3 (DataONE object metadata)
        - publisher dataset metadata link is https://pasta.lternet.edu/package/metadata/eml/knb-lter-ntl/351/3
        - publisher dataset link is https://pasta.lternet.edu/package/data/eml/knb-lter-ntl/351/3/99c3d1eb81740bcea565e09f1d56df2b (DataONE object metadata)
- Example 2: https://cn.dataone.org/cn/v2/object/doi:10.18739%2FA2027H
        - publisher dataset link is doi:10.18739%2FA2027H
- Example 3: https://cn.dataone.org/cn/v2/resolve/urn%3Auuid%3A791d2bf8-a081-42b9-bd58-92f8f1f84c34 (DataONE object metadata)
        - publisher dataset link is ???
        - dataset/dataTable/physical/distribution/online/url has a link to https://cn.dataone.org/cn/v2/resolve/urn:uuid:6f5d7930-c01d-42a8-9ec7-e1dcbf0c9630
                - which says "NotAuthorized - 1040: READ not allowed on urn:uuid:6f5d7930-c01d-42a8-9ec7-e1dcbf0c9630 for subject[s]: public;"


Jorrit - DataONE tracks metadata (EML). One dataset descriptor (same thing) might have multiple URLs

Jose - my concern is that we should be more rigorous in the paper. Things I see:
1. When we speak of networks, they are kind of fuzzy entities (we haven't yet defined them well); if we say 50% of the URLs in a network are unreliable, we have to have a denominator. For iDigBio and GBIF, we are not monitoring all of the URLs; the URLs we monitor are not the ones iDigBio serves. It would be good to say exactly what subset of URLs we are monitoring. For example, for iDigBio's citation guidelines, we are not monitoring the URLs they suggest to cite. We should say "For this organization, we monitored the URLs described here..."
1. The apples-to-apples thing: it's fine to look at different kinds of URLs for each network, but we should also say what the expectations are for each network (for BHL, we expect minimal content drift). It's inevitable that people will take our figures and make comparisons between organizations. The number that characterizes content drift in BHL does not mean the same thing as the number that characterizes content drift in publishers.

Jorrit - agreed, we should provide context and expectations and explanations for what we expect from data networks, and what it (doesn't) mean when reliability changes. We could even provide an appendix explaining how we get the data for each network

Jose - let's have a section on what we monitored. "For GBIF, these are the URLs we monitored. We understand that GBIF serves datasets at URLs other than the ones we monitored. We are only reporting on a fraction of URLs, and this is the fraction"

Jorrit - it may be easier to describe what we monitored vs. what we did not monitor

Jose - this line in the abstract is wrong:

"we took periodic inventories of the data served by major biodiversity aggregators"
-> "we took periodic inventories of the data registered in major biodiversity aggregators"

Jose - I suggest a section that says exactly what we monitor and very clearly says that all quantitative evaluations of these networks are based on what we track (which is [blah])

Jorrit/Jose - let's not present at SPNHC