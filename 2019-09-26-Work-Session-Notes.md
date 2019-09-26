## Worksession 26 Sept 2019 

13:00 EST
Michael, Icaro (absent), Jorrit, Parth (absent)

# Shopping list
1. systemd timer on preston.acis.ufl.edu -- let's switch to using the .jar
1. Zenodo -- just use the latest version
1. HDFS storage
1. Work on the paper
1. Draft an email to the editor of BioScience

# Notes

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