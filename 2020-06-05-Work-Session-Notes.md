Welcome to The Carpentries Etherpad!

This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of The Carpentries community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

Previous notes https://github.com/bio-linker/organization/wiki/2020-03-06-Work-Session-Notes 

## Worksession 5 June 2020 / 17:30 EST

Michael / Jorrit

Agenda:
 -1. setup Michael's development environment
  0. discuss Preston issue https://github.com/bio-guoda/preston/issues/32 - 
  1. document a new issue that describes how parsing events and download/generation events should be linked.
  2. make a plan for updating the iDigBio figure in the paper (e.g., patching existing logs, analyzing the impact of the RSS parsing bug on iDigBio, create a workaround perhaps using the order in which the provenance logs are generated to associate generation events with parse events, implement changes to address linkages) 
  3. define digital specimen object references / and define digital specimen object (paper #2)
  4. GloBI parasite tracker connection (e.g., associated parasite-host specimen) - use case  (paper #2)

Action items:

1. (Michael, ongoing) suggest improvements the data publication readme. 
2. (Michael, ongoing) find example in provenance log speak that describes a dataset that changes both content and URL and connect this to the added benefits of having a NSid registry. 
3. (Michael, ongoing) make a draft figure similar to the NSid figure (page 11. of whitepaper) that shows the current Preston provenance model, taking into account that datasets are collections of digital specimen objects and that a single digital specimen object can be seen as a dataset with only one record. 
4. (Jorrit, done) look for journals to resubmit our paper to
5. (Michael) Make an issue about replacing triples to quads

Notes:

New issues:
- issue 1: issue a command that takes a stream of RDF statements from stdin and produces RDF statements that describe the process of computing some other hash, e.g. tikatlsh hash.
- issue 2: method to have an operation on an RDF dataset which would calculate and document the similarities between certain hashes.

Jorrit - We need to say "this tikatlsh hash is x distance from this other tikatlsh hash"; for optimization, have a way to only document hashes which are reasonably close (using Lucene)

Try again:
- issue 1: populate index and get nearest neighbors
- issue 2: describe in RDF the similarity between hashes (find the language)

Michael - Digital Data folks mentioned Pachyderm: https://www.pachyderm.com/

Jorrit - off topic -- next wednesday I have meetings 2pm and 4pm (Wednesday is bad, unless maybe 8am?)

Jorrit - Lucene has "fake words" that may be useful index representations for hashes (?); the point is, look into fake words; there are existing strategies for doing fuzzy searches with hashes (Approximate Nearnest Neighbors?)





