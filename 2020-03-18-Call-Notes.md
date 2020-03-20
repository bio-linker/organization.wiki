    Welcome to The Carpentries Etherpad!


This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of the Software Carpentry and Data Carpentry community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

previous notes https://github.com/bio-linker/organization/wiki/2020-03-11-Call-Notes 

## Date / Time 
18 Mar 2020 14:00 EST (Wed) 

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
1. (Jose, done) to look into the travel budget and see whether either Jorrit can attend Digital Data in Biodiversity research.
1. (Jorrit, done) - look into using Jetstream for our large scale computation needs
1. (Michael, ongoing) - implement activity tracking in Preston
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit, Jose) - to share candidate titles for talks at TDWG and/or Digital Data
1. (Michael, Jorrit) - look into blocking methods appropriate for dwca datasets / records

## Notes

Jorrit - give an overview of discussion with Carl https://github.com/cboettig/contenturi/pull/28#issuecomment-598848259 

Jorrit - give over view of discussion with David Shorthouse https://github.com/bio-guoda/preston/issues/49 on the use of keeping track of specimen record datasets

Jorrit - recall hyperminhash, a way to calculate overlap between sets in a scalable fashion / quickly estimate cardinality

Jorrit - need to work through problem of narrowing search space to cluster similar datasets or records (blocking)

Jorrit - graph (context) approach (find nearby datsets in the provenance) versus looking through content itself and searching for similarities

Michael - I'd like to quantify the uncertainty related to associations between datasets and/or records, or perhaps relationships between datasets and entities like people or taxa . For example: 

Example: record A -> rabbit, record B -> cat, we can compute similarity(A, B)
But if we have a record C -> dolphin, maybe we can't trust our similarity() function anymore because "dolphins" fall outside the domain of the training set

Jorrit - we might need to find a way to "quantify context", e.g. looking through provenance and finding shared domain names

Jorrit - let's talk about training sets. 

Michael - if we can formulate the task of assigning a similarity between datsets / records in simple term, we might be able to crowdsource the creation of a labeled test set. Perhaps easiest would be take a dataset and create a new slightly altered version of that datasets, then let some method figure out how to link the slightly altered data back to its original. Looking for good example of naturally evolving datasets. 

Jorrit - look for active and drifting DwC-A endpoints and take the versions as samples. E.g., https://github.com/bio-guoda/preston/issues/47#issuecomment-599835705 . I hear a reoccurring request for 1. relating URLs to Hashes and 2. finding versions of datasets produced by URLs or institutions. (URL is a proxy for institution) . 

Jorrit - what if we make a big grid where every square (or pixel) gets a color based on the state. We could make different views of it, e.g. group by URL, institution, etc.

Michael - Katherine and Andrew are working on a web ui and query engine to help visualize preston provenance logs. 

Jose (in absentia) - there's budget for both Michael and Jorrit to added SPNHC and iDigBio summit

<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.12</version>
    <scope>test</scope>
    <exclusions>
        <exclusion>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>org.hamcrest</groupId>
    <artifactId>hamcrest-all</artifactId>
    <version>1.3</version>
    <scope>test</scope>
</dependency>



