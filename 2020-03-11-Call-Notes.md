previous notes https://github.com/bio-linker/organization/wiki/2020-03-04-Call-Notes 

## Date / Time 
11 Mar 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose (absent)

 ## Agenda  
1. previous action items 
1. Plan conference agenda, abstract submission and attendance
      * SPNCH Edinburgh June 2020 - (deadline passed, abstract submitted)

    * idigbio-summit-TDWG Sept 2020 (deadline March 31 2020) 

    * Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 

1. discuss recently discovered Preston bug https://github.com/bio-guoda/preston/issues/32 - root cause + monitoring + future prevention
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contenturi .
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio )
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" 
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing)
1. Discuss follow-up grant opportunities
1. Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS. 


## Action Items
1. (Michael, done) - publish 10 Feb 2020 presentation to iDigBio folks on OSF. 
1. (Jorrit/Michael, ongoing) - add support for recording RSS parse activities in provenance log (new feature)
1. (Michael, ongoing) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Michael, done) - add a new feature request to allow online-enable reprocessing of preston provenance logs
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digtal specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose, ongoing) to look into the travel budget and see whether either Jorrit can attend Digital Data in Biodiversity research.
1. (Jorrit, done) - look into using Jetstream for our large scale computation needs
1. (Michael, ongoing) - implement activity tracking in Preston
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit, Jose) - to share candidate titles for talks at TDWG and/or Digital Data

## Notes

Jorrit - I realized something while fixing the copy-to-other-drive bug; we might want to consider automating the figure generation?

echo "<seedURL> hasVersion _:blah ." | preston process

echo something | preston process --offline

Jorrit - maybe write a test case for preston process online and offline mode. Once you have test, you can safety go to town on the CmdProcess implementation (e.g., CmdProcess extends CmUpdate and remove all CmdProcess implementations). 

Michael - I accidentally made preston repeat statements infinitely but this was not caught by a test case

Jorrit - regarding infinite-loop-archiver-echoing-statements bug -- suggest to remove fix locally, then make a test case to catch it, then reapply fix and it should be green!

Michael - about the next step in introducing activity uuid to 

Jorrit - review uses of WAS_ASSOCIATED_WITH

<https://api.gbif.org/v1/dataset> <http://purl.org/pav/hasVersion> _:f76529de-4772-38b1-b4b5-c9206a6eb45e .


Stream<Quad> stream = StreamSupport.stream(Spliterators.spliteratorUnknownSize(quads, Spliterator.ORDERED), false);

Jorrit - going forward, things to look at: methods to use in our entity resolution/comparison 

1. Make doUpdate test case pass without filtering out default graph names
2. Make sure there are no blanks in the (e.g. CmdUpdate, CmdList, CmdProcess) output in the graph names, subjects, or objects
