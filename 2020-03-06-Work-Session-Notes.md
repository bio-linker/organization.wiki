Previous notes https://github.com/bio-linker/organization/wiki/2020-02-17-Work-Session-Notes 

## Worksession 6 Mar 2020 / 14:00 EST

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

Jorrit - re-iterates that the RSS iDigBio issues has been solved / we are not going to try to patch using urls from GBIF /

Jorrit - might ask who replaced Kevin Love in maintaining these datasets? Other person -- Joanna (predecessor of Kevin Love)

Michael - suggest to include the iDigBio datarecord sets in the Preston observatory. The iDigBio teams sees that list as a representative of the iDigBio network.

Jorrit - I'd be curious to see how much overlaps there is between the iDigBio datarecord sets and the publishers list. 

Michael - Preston implementation: activity tracking

Reification:
Option 1) Explode triples
    event generatedStatement statementX <--- UUID
    statementX hasSubject rssActivityId
    statementX hasVerb hadMember
    statementX hasObject someURL
Option 2) Implode triples using e.g. provenance hashes
    event generated hash://aaaaa
    inside hash://aaaaa file
        rssActivityID hadMember URL hash://aaaaa

```
activityId1 isA activity _:activityId1
statement1 _:activityId1
statement2 _:activityId1
statement3 _:activityId1
statement4 _:activityId1
activityId1 endedAt 12:42 _:activityId1 <-- this triggers filling of _:activityId1 with hash://aaaaa
activityId2 isA activity **hash://bbbbb
activityId2 wasInformedBy activityId **hash://bbbbb
statement5 **hash://bbbbb
statement6 **hash://bbbbb
activityId2 endedAt 12:42 **hash://bbbbb <--- triggers hash calculation of lines 32-35, logs quads into provenance with hashes (**hash://bbbbb)
```

In the queue:
    (statement1, activityId1),
    ...


Then we replay....

```
activityId1 isA activity hash://aaaaa
statement1 hash://aaaaa
statement2 hash://aaaaa
statement3 hash://aaaaa
statement4 hash://aaaaa
activityId1 endedAt 12:42 hash://aaaaa
activityId2 wasInformedBy activityId1 hash://bbbbb
statement5 hash://bbbbb
statement6 hash://bbbbb
activityId2 endedAt 12:42 hash://bbbbb
```

z. Replace (crawl wasStartedBy Preston) with (crawl wasAssociatedWith Preston)
0. Replace triples with quads
1. We need something to calculate hashes on closing events, then replace activityIds with hashes
2. (We run the processors)
3. We need something to replace the "4th rails" from hashes to activityIds
4. Implement new parser activity <--------- emitted by the processors themselves

First, don't add new functionality --- just connect crawl event with generation events via a 4th rail
Test: We want this to produce the same "wasInformedBy" statements as before using the 4th rail

This allows us to replace the ActivityContext with a utility function that just grabs a quad and retrieves the graph label -- instead of using quad.GetGraphLabel, to make this modification more incremental and avoid rewriting test cases... in the name of modular design (thumbs up)


