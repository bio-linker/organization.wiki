previous notes https://github.com/bio-linker/organization/wiki/2020-02-19-Call-Notes 

## Date / Time 
26 Feb 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael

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
1. (Michael, ongoing) - publish 10 Feb 2020 presentation to iDigBio folks on OSF. 
1. (Jorrit/Michael, ongoing) - add support for recording RSS parse activities in provenance log (new feature)
1. (Michael, ongoing) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Michael) - add a new feature request to allow online-enable reprocessing of preston provenance logs
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digtal specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose) to look into the travel budget and see whether either Jorrit can attend Digital Data in Biodiversity research.
1. (Jorrit) - look into using Jetstream for our large scale computation needs
1. (Michael) - implement activity tracking in Preston

## Notes

Jorrit - Two big things going forward: 1) figuring out how to update figures for submitted paper and 2) what the next paper's going to look like

Michael - there's enough information in  the existing logs - using order to determine context; 1st patch/feature - activity -> wasInformedBy . 2nd patch/feature is the recording of the parse events to connecting parsed content refereced by content-hash uri to the resulting resource locations. These location are then used by download events to continue the provenance chain.

Jorrit - should we continue to use "hadMember" as an outcome of a parse event? 

Michael - I am ok with keeping had member.

Michael - linking to parse event to the download event directly. I'd like make sure that the download event was trigger / informed by the parse event that found the resource location. 

Michael - About the implementation of #2 - capturing parse events . 

Michael - architecture vision - cause -> effect can be inferred without - "it" knowns who emitted statements, and now what statement caused it. See https://github.com/bio-linker/organization/wiki/InformActivities.png

Current practice:

input for RSS reader (process):
 <RSS url> <hasVersion> <RSS hash>

current output of RSS reader (emit): 
 <RSS url> <hasVersion> <RSS hash> + 
 <RSS hash> <hadMember> <dataset url>

New way:

input for RSS reader (process):
 <RSS url> <hasVersion> <RSS hash>

new output of RSS reader (emit): 
 <RSS url> <hasVersion> <RSS hash> + 
 <UUID> <type> <Activity>
 <uuid> <description> "RSS parsing event"@en
 <uuid> <qualifiedGeneration> <...>
< > wasInformedBy <uuid_download>
< > uses <RSS hash>
< > generated "giant list of statements <RSS hash> <hadMember> <dataset url>" (hash of nquads) 

giant list of statement contain the hadMember statements ina ddition to all trigger download events from the parsed locations. Similar to how we now link provenance logs to each other in a "blockchain". 


giant list:

"triple explosion" approach to "citing" a statement referring to a statement
uuid1 is a statement
uuid1 hasSubject RSS hash
uuid1 hasVerb "hadMember"
uuid1 hasObject <data set url> 

"hash approach" 

<statemenets hash> is a <bunch of a statement in nquads>
<some qualitifed generation uuid> generated hash of ("giant list of statements <RSS hash> <hadMember> <dataset url>")

e.g., https://www.w3.org/DesignIssues/Reify.html There is a W3C document that explicitly refers to these two approaches. Mostly, the exploding method is used. 

Jorrit - right now each crawl's output provenance has one shared namespace (the hash of the generated provenance log). If preston did x crawls, then preson ls outputs statements under x different namespaces

Jorrit - repeated statements should not be ignored, otherwise statements in one context might be associated with other contexts

Michael - one lingering reservation;
"preston ls | some processor thing | preston process"

implicitly: "preston ls | some processor thing | drop namespace | preston process"

hash://sha256/1234 is calculated from lines 12-30 in hash://sha256/slslsls (just archiving) ~ file system level / implementation and optimization detail

preston cat hash://sha256/slslsls | tail +n12 | head -n18 | sha256sum --> hash://sha256/1234

preson ls | 

<start end boundary>
<uuid> is a <activity>
<uuid> <startedAt> <time> <_:placeholder event uuid as blank>
<subjectalalal> verbbla objectbla <_:placeholder event uuid as blank> .
....
<uuid> <endedAt> <time> <_:placeholder event uuid as blank>
<end event boundary>

edded at "informs" the archive process to serialize and hash all statement with specific "placeholder event uuid as blank

--> 
<subjectalalal> verbbla objectbla <_:placeholder event uuid as blank> . -->

How does a pars event know what to put into the "informedBy" ?

The parser received a quad:

<url> <hasVersion> <hash://sha256/12345> <hash://hash256/678> .

then, parser emits things like

<uuid generation> qualitifedGeneration

<uuid generation> uses hash://sha256/12345
<uuid generation> wasInformedBy <some other uuid>

where the event identifier is the hash://sha256/678

<uuid> is a <activity> . 
<uuid> <endedAt> <time> <_:placeholder event uuid as blank>

after serialization:

<uuid> <endedAt> <time> <hash://sha256/....>


<subjectalalal> verbbla objectbla <hash://sha256/1234> .

content archiver 
statement archiver 

activityTracker/Serializer implements Processor

  List<Processor>
  
 public void on(statement) {
 for each Processor
create tmp queue / receiver <---- instead of creating temp queue, we give each processor its own queue in the createProcessors() function?
triggering activity uuidX = lookup associated activity uuid for statement
agents.on(statement, receiver)
if (receiver.nonEmpty or nothing emitted) {
append "activity started" by agent.getUUID() <-- hard coded for each implementation of a agent + description 
append "activity was informed by" uuidX
append "activity ended"
serialize and hash 
     emit(all statements in namespace)
}
 
 }
 
 Alrday implemented for the global namespace (e.g., crawl namespace)


emit() {
for all listeners:
do listener.on()

was anything added to the statement queue? if so
append "activity started"
append "activity ended"
serialize and hash
emit 
}

Jorrit - how can we make progress on paper #2? Three things
1. Mainenance of existing stuff and publication
2. Work on paper #2
3. Think past September

Jorrit - research question: how do we link records together across a corpus of ~4 billion records?

Jorrit - we might use dataset similarity to reduce search space; if two datasets don't overlap at all, why bother digging into records? Dataset/record/network similarity

Jorrit - we've figured out versioning, now we need to figure out environment and methods

a:b

hash://blahblah
