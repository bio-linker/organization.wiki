Previous notes at [[2019 06 14 Work Session Notes]].

## Date / Time 
20 June 2019 13:00 EST (Fri)  

video/voice @ https://ufl.zoom.us/j/9684605780 (meeting ID: 968-460-5780)

notes @ https://pad.carpentries.org/eager-workshop

## Attendees 
Jorrit, Icaro, Michael

## Summary
We examined the preston.acis.ufl.edu server and attempted making some changes to merge the existing data already on the server with the new data rsyncd from deeplinker.bio. The old repository used a three-directory structure and a data folder (aa/bb/cc/data) and stored more metadata; the new format uses a two-directory structure (aa/bb/) and omits both the data folder and the extra metadata. After running a few scripts to update most of the format, we began an rsync of deeplinker.bio's data that likely will not complete until next week.

preston.acis.ufl.edu contained two leftover data repositories (last modified date: 10/2018):
 - /mnt/preston.acis.ufl.edu_data/data.preston.acis.ufl.edu
 - /mnt/preston.acis.ufl.edu_data/data.preston.guoda.bio

We emptied .../data.preston.acis.ufl.edu/ and made the changes described above to .../data.preston.guoda.bio/. These folders contained millions/billions of files. Making simple changes (reorganizing directory structure, changing permissions, etc.) takes a very long time (many hours), especially since the server uses an NFS drive. Maybe we can exploit the networked storage to allow the GUODA cluster to read directly from the Preston data saved by preston.acis.ufl.edu?

We composed an email for admin@acis.ufl.edu to ask a few questions about moving forward with the setup of preston.acis.ufl.edu (see below).

## Next Steps
1. Michael - extend the expected results in the README of preston-scripts to include things like expected hashes, hdfs -cat etc.
1. Jorrit - move idigbio-spark lib out of s3 into "free" zone
1. Jorrit - sent scripts to Icaro to start synchronizing preston observatories
1. Icaro - set up webserver and make it accessible through preston.acis.ufl.edu or similar

## Notes
Icaro, Michael, Jorrit

goals:
1. advice on setting up a Preston observatory / remote
2.  many questions to be answered

Notes - 

Jorrit - went to a workshop in Champaign, IL and worked in detecting identification keys in BHL https://github.com/bhl-gn-workshop/Identification-Key-Finder

Michael - network bottlenecks are slowing down access to preston archives. (e.g., network access to server in Germany are cause of bottleneck).

Icaro - ACIS server room may have unused hardware we can use for our own experiments

Jorrit - as we are trying to setup a preston data archive / https://github.com/bio-guoda/preston#docker to run preston in container

Jorrit - for configuration on how preston images are built - https://github.com/bio-guoda/preston/blob/master/pom.xml#L140 / notice the "update" default argument

Jorrit - 
```shell
# 

Jorrit - find data.preston.  | head 

```

Jorrit - /00/00/00/00001231342435/data -->  /00/00/00001231342435

Michael - created issue https://github.com/bio-guoda/preston/issues/11. Michael or Andrew will fix it.

Jorrit - script to migrate old preston folder structure to new one:

sed -e "s+/data++g" | sed -e "s+.*/++g" | awk '{ print substr($1,1,2) "/" substr($1,3,2) "/" $1 }' 

```shell
$ echo "31/85/8b/31858b0c840ec76d23b7de2b4b0ce8339957f9cdd925f236861f26ae6b35eff9/data" | sed -e "s+/data++g" | sed -e "s+.*/++g" | awk '{ print substr($1,1,2) "/" substr($1,3,2) "/" $1 }' 31/85/31858b0c840ec76d23b7de2b4b0ce8339957f9cdd925f236861f26ae6b35eff9 
```

find . -type f | pv -l > list.txt
cat list.txt | sed -e "s+/data++g" | sed -e "s+.*/++g" | awk '{ print substr($1,1,2) "/" substr($1,3,2) "/" $1 }'
paste list.txt migrated.txt | xargs -L1 mv

Everyone - how do we get our files from preston.acis.ufl.edu into HDFS?

Jorrit - file system is NFS - can we map this to the jupyter server?


---- Email to send to Ron ----

Hi Ron!

I've attached Jorrit and Icaro here.

In the preston.acis.ufl.edu node, there is a NFS drive storage10-10gnfs.acis.ufl.edu:/data/preston.acis.ufl.edu_data where we are currently running our Preston tool.
Do you know where that drive is physically located? Can we logically attach it to other machines?

What is the best setup to pull in the Preston data? Right now we are trying to rsync to an existing server. What is the most efficient way to get that local data into HDFS? What would be a good strategy to expose data using a webserver? The mapping would be, for example,

/mnt/preston.acis.ufl.edu_data/data.preston.acis.ufl.edu/4e/d6/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74
can map one of these formats:
https://preston.acis.ufl.edu/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74

And how should we go about getting a signed SSL certificate for preston.acis.ufl.edu? Can we use letsencrypt.org?

Thanks,
Michael

---- END OF EMAIL ----

Other possible formats:
https://preston.acis.ufl.edu/4e/d6/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74
or
https://preston.acis.ufl.edu/hash://sha256/4ed6615b683d8886cf9c162339edbbc12baf97f0441c646b7de246da583cbc74