## Date / Time 
14 June 2019 13:00 EST (Fri)  

video/voice @ https://ufl.zoom.us/j/9684605780 (meeting ID: 968-460-5780)

notes @ https://pad.carpentries.org/eager-workshop

## Attendees 
Jorrit, Icaro, Michael

## Summary
We analyzed the Preston migration scripts line-by-line (https://github.com/bio-guoda/preston-scripts), including preston2hdfs.sh, dwca2parquet.sh, spark-job-submit.sh, and spark-job-dwca2parquet.json. Each script was modified as needed, then executed on the GUODA cluster. For the examples we reviewed this meeting, we used the preston-amazon dataset, but going forward, we will rsync the full Preston dataset (deeplinker.bio) to a local server (preston.acis.ufl.edu).

## Next Steps
1. Michael - extend the expected results in the README of preston-scripts to include things like expected hashes, hdfs -cat etc.
1. Jorrit - move idigbio-spark lib out of s3 into "free" zone
1. Jorrit - sent scripts to Icaro to start synchronizing preston observatories
1. Icaro - set up webserver and make it accessible through preston.acis.ufl.edu or similar

## Notes
Worksession 14 June 2019 

Icaro, Michael, Jorrit

goals:
1. identify status / data practices for /guoda/data 
2. (jorrit) get feedback on preston remotes concepts
3. (jorrit) get feedback on preston-scripts (monitoring / data transformation) . (icaro) Q&A on the same.
4. (Michael) go through / review scripts line-by-line 
5. (jorrit, nice to have) show configuration of https://deeplinker.bio (aka https://preston.guoda.bio). 
1. (Michael) explain dwca2parquet (please)

notes:

Michael and Icaro are working on setting up a virtual machine to locally host Preston data . (a future https://preston.acis.ufl.edu ?)

Icaro - not quite sure what all the parameters in the preston2hdfs.sh mean. Suggest highlight which parameters are likely to change and help user somehow. 
Jorrit - likely to change are source and target preston2hdfs.sh . Suggests to use getopts.
Icaro - I have images for run through, where to put the images. 
Jorrit - See https://github.com/bio-guoda/preston/blob/master/README.md for example on how to include images in markdown. 
Jorrit - supported spark version in cluster is 2.2.0 - any 2.x should probably be sufficient for connecting to acis spark cluster.