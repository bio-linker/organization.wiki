Previous notes https://github.com/bio-linker/organization/wiki/2020-02-03-Work-Session-Notes 

## Worksession 17 Feb 2020 / 14:00 EST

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

Notes:

(Jorrit) provides some intro to usage of maven, running a test case, adding a test case, creating github release, seeing the travis-ci.org check run, committing code. 

Michael - last time, Jorrit highlighted the problematic line in the script to extract iDigBio provenance from the combined provenance logs -- https://github.com/bio-guoda/preston-scripts/blob/master/query/select-idigbio.sparql#L20 

Jorrit - just opened an issue for quality parse event at https://github.com/bio-guoda/preston/issues/33 .

<hash://sha256/7dbc4e6ac915ab8acfea97a82b2252c8c56ac6acfb0e4f89b972d552fa75538d> <http://www.w3.org/ns/prov#wasGeneratedBy> <124b8bdb-00f4-4633-8f16-1d4108a67a63> .
<hash://sha256/7dbc4e6ac915ab8acfea97a82b2252c8c56ac6acfb0e4f89b972d552fa75538d> <http://www.w3.org/ns/prov#qualifiedGeneration> <285cef08-fcfc-4acd-bf51-c1f73d283f72> .
<285cef08-fcfc-4acd-bf51-c1f73d283f72> <http://www.w3.org/ns/prov#generatedAtTime> "2020-02-17T15:37:38.214Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> .
<285cef08-fcfc-4acd-bf51-c1f73d283f72> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Generation> .

<285cef08-fcfc-4acd-bf51-c1f73d283f72> <http://www.w3.org/ns/prov#activity> <124b8bdb-00f4-4633-8f16-1d4108a67a63> .

This associates the download event (i.e. 285c...) with the crawl event (i.e. 124b...) . 

<285cef08-fcfc-4acd-bf51-c1f73d283f72> <http://www.w3.org/ns/prov#used> <https://ropensci.org> .
<https://ropensci.org> <http://purl.org/pav/hasVersion> <hash://sha256/7dbc4e6ac915ab8acfea97a82b2252c8c56ac6acfb0e4f89b972d552fa75538d> .


crawl event definition:

<124b...> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Activity> .
<124b...> <http://purl.org/dc/terms/description> "A crawl event that discovers biodiversity archives."@en .

for parse events, we'd like to say:

<some UUID> is a Activity
<some UUID> uses <hash://sha256/...> <--- RSS feed
<some UUID> wasInformedBy <some download/generation activity UUID>

<285cef08-fcfc-4acd-bf51-c1f73d283f72> <http://www.w3.org/ns/prov#activity> <124b8bdb-00f4-4633-8f16-1d4108a67a63> .

--->

<285cef08-fcfc-4acd-bf51-c1f73d283f72> <http://www.w3.org/ns/prov#wasInformedBy> <124b8bdb-00f4-4633-8f16-1d4108a67a63> .

https://github.com/bio-guoda/preston/issues/34

.... lots of talk about possible implementations ...

(Michael) we need to make a shopping list
1. Preston should be made to generate parsing events (https://github.com/bio-guoda/preston/issues/33)
2. Preston should use "wasInformedBy" instead of "activity" where necessary (https://github.com/bio-guoda/preston/issues/34)
3. Need to patch existing provenance logs with "wasInformedBy" for each bad "activity" statement (https://github.com/bio-guoda/preston/issues/34)
4. Write new test case for RSS feed parsing (https://github.com/bio-guoda/preston/issues/35)
5. Look at logs generated for iDigBio to see how many URLs were affected by the bug and if any information was missed. Need to calculate the number of URLs coming from GBIF versus the number of URLs from iDigBio. Lists of URLs can be made by running RSS feeds through preston process. --> `preston ls | preston process` should output URLs for the data network, then do a diff with URLs associated with GBIF. Can do "cat" for each of the provenance logs rather than doing "preston ls" to make it easier to see per-crawl statistics. This should all result in a script in preston-scripts for calculating URL overlap between provenance logs (https://github.com/bio-guoda/preston/issues/36)

Jorrit - should do #5 first to assess urgency for #1

Jorrit - if someone wanted to dip his/her toes into Preston, #2 would be a good starting point

Jorrit - we can track these action items in issues
