## Date / Time 
6 June 2019 14:30 EST (Thu)  

video/voice @ https://ufl.zoom.us/j/9684605780 (meeting ID: 968-460-5780)

notes @ https://pad.carpentries.org/eager-workshop

## Attendees 
Jorrit, Icaro, Michael

## Summary
We walked through several methods of using Preston to find the raw data for three occurrence records listed on SEINet (see http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724; more details at [[Duplicate Detection Definitions]]). The exact steps we followed can be traced in the Notes section below. We were able to find the records associated with institutions (ASC and MNA) but could not find the third record, which in SEINet is listed under "General Research Observations (SEINet)" rather than a specific institution. If we convert the Preston data into parquet format, we should be able to search for the third record by searching for its record ID.

## Next Steps
1. UFL should get access to all data. 
2. We need a way to convert dwca into flat files. (Jorrit to share prior work on this)
3. Start doing data experiment

## Notes

Michael - to add example of 3 duplicate records in https://github.com/bio-linker/organization/wiki/Duplicate-Detection-Definitions 

Icaro - how to find those duplicate records?

Jorrit - data/

1. brute force find record by [some id] - 
find . -type f | parallel zipgrep [some id] {1}

2. find data portal and only look at archives produced from there (brute force + limit search)

    figure out which ipt / portal the data is coming from / ser

    query the preston dataset graph and get a list of archive hashes

    for each archive hash do 1. 


3. tranform all preston data into parquet files, then use spark to query for some identifiers

4. transform all the preston data in to bz2 text files (expanding zips to bz2 compressed text files), use spark to brute force scan the lines


Shoppinglist of find the source of the three records discussed in 04 June 2019 meeting . 

1. get a list of identifying information for the records -

a) http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724

    Occurrence ID (GUID): 19e6558f-929c-4971-802a-6da90f1dd429  Record Id: 19e6558f-929c-4971-802a-6da90f1dd429

    iDigBio: https://www.idigbio.org/portal/records/a41c5580-1208-48da-8c78-f20df02993d7

b) http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287

    Occurrence ID (GUID): 49780732-3411-45d0-9f61-25e87e4bef57 Record Id: 49780732-3411-45d0-9f61-25e87e4bef57

c) http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7254368

    Occurrence ID (GUID): 2af423e3-24c7-430b-b8cb-cb245dfb3db6 Record Id: 2af423e3-24c7-430b-b8cb-cb245dfb3db6


2. get all the archives / or the relevant archives
3. scan through the (relevant) archives using the identifying information



----- getting preston crawl history 

// getting history tree from a remote
preston history --remote https://deeplinker.bio/ 

// getting the provenance logs from a remote
preston ls --remote https://deeplinker.bio/ 

// get last 6 logs 
preston history -l tsv | tail -n6 | cut -f1 | parallel preston get {1} --remote https://deeplinker.bio/ | grep seinet | head -n1

expected:
<a9dfa037-425b-442b-8974-94487c29114e> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/webservices/dwc/rss.xml> . <http://swbiodiversity.org/seinet/webservices/dwc/rss.xml> <http://purl.org/dc/elements/1.1/format> "application/rss+xml" . 

preston history -l tsv | tail -n6 | cut -f1 | parallel  preston get {1} | grep seinet | sort | uniq > candidates.nq

cat candidates.nq | head -n2 

expected:
<0a253541-84bc-434c-b550-0a1b00856be2> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/content/dwca/NPS-BAND_DwC-A.eml> . 
<0a253541-84bc-434c-b550-0a1b00856be2> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/content/dwca/NPS-BAND_DwC-A.zip> . 

// get a list of all the lines in the provenance logs that include both seinet and ASC 
preston history -l tsv | tail -n6 | cut -f1 | parallel preston get {1} | grep seinet | grep ASC | head -n2 

expected:
<17a53c97-835b-409e-8a9a-c9a7307a4965> <http://www.w3.org/ns/prov#hadMember> <http://swbiodiversity.org/seinet/content/dwca/ASC_DwC-A.eml> . <http://swbiodiversity.org/seinet/content/dwca/ASC_DwC-A.eml> <http://purl.org/dc/elements/1.1/format> "application/eml" . 

// get an EML file related to 
preston get hash://sha256/c98e358170614f23110b5a7d8c51edabb3baae71976a5ed11a5fef4ec980266c --remote https://deeplinker.bio/ 

expected: 
<?xml version="1.0" encoding="UTF-8"?>
<eml:eml xmlns:eml="eml://ecoinformatics.org/eml-2.1.1" xmlns:dc="http://purl.org/dc/terms/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="eml://ecoinformatics.org/eml-2.1.1 http://rs.gbif.org/schema/eml-gbif-profile/1.0.1/eml.xsd" packageId="3bfb6f5f-17e1-4e5d-a3a0-ae2854d3312a" system="http://symbiota.org"
...

preston get hash://sha256/7ff3ae510ca80b6f6b82a52e097f220c64f1f02638d9d8c48c35a174d1c6cdcb --remote https://deeplinker.bio/ > output.zip

zipgrep "19e6558f-929c-4971-802a-6da90f1dd429" output.zip

expected:
Record Id: 19e6558f-929c-4971-802a-6da90f1dd429

7862724,ASC,,,17a53c97-835b-409e-8a9a-c9a7307a4965,PreservedSpecimen,19e6558f-929c-4971-802a-6da90f1dd429,ASC00110062,,Plantae,Magnoliophyta,,Poales,Cyperaceae,"Carex scoparia",1013,"Schkuhr ex Willd.",Carex,scoparia,,,,,,,,cf,,"G. Rink; J. Ledbetter",13300,2015-07-01,,,,,,,,,,,,,"Pinus ponderosa",,,,,,,USA,Arizona,"Coconino County",,"St. Joe Spring north of Forest Lake Estates",,34.34689,-110.79383,WGS84,,,,,,,,2292,,,,,,,,mkw85,"2015-10-28 18:47:13",http://creativecommons.org/licenses/by/3.0/,"Deaver Herbarium",,urn:uuid:19e6558f-929c-4971-802a-6da90f1dd429,http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724

find data -type f | parallel zipgrep 19e6558f-929c-4971-802a-6da90f1dd429 {1} 

Pro tip - 
  grep ".*" output.zip
  
hash://sha256/afcbdf53bb047dcd4cbdf7fc6473814cd58061c346339d9af0bb0fcdf3cda73a
Record Id: 49780732-3411-45d0-9f61-25e87e4bef57

13184287,MNA,,,5418318a-215b-43a2-bbd5-6376f28033fe,PreservedSpecimen,49780732-3411-45d0-9f61-25e87e4bef57,B.38828,,Plantae,Magnoliophyta,,Poales,Cyperaceae,"Carex scoparia",1013,"Schkuhr ex Willd.",Carex,scoparia,,,,,,,,cf,,"G. Rink; J. Ledbetter",13300,2015-07-01,,,,,,,,,,,,,"Pinus ponderosa",flowering,,,,,,USA,Arizona,"Coconino County",,"St. Joe Spring north of Forest Lake Estates",,34.34689,-110.79383,WGS84,,,,,,,,2292,,,,,,,,ko226,"2017-02-23 12:55:29",http://creativecommons.org/licenses/by-nc/3.0/,,,urn:uuid:49780732-3411-45d0-9f61-25e87e4bef57,http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287

using the same method . . . we found: 

preston get hash://sha256/afcbdf53bb047dcd4cbdf7fc6473814cd58061c346339d9af0bb0fcdf3cda73a --remote https://deeplinker.bio/ > output2.zip

zipgrep "49780732-3411-45d0-9f61-25e87e4bef57" output2.zip

Record Id: 49780732-3411-45d0-9f61-25e87e4bef57
occurrences.csv:13184287,MNA,,,5418318a-215b-43a2-bbd5-6376f28033fe,PreservedSpecimen,49780732-3411-45d0-9f61-25e87e4bef57,B.38828,,Plantae,Magnoliophyta,,Poales,Cyperaceae,"Carex scoparia",1013,"Schkuhr ex Willd.",Carex,scoparia,,,,,,,,cf,,"G. Rink; J. Ledbetter",13300,2015-07-01,,,,,,,,,,,,,"Pinus ponderosa",flowering,,,,,,USA,Arizona,"Coconino County",,"St. Joe Spring north of Forest Lake Estates",,34.34689,-110.79383,WGS84,,,,,,,,2292,,,,,,,,ko226,"2017-02-23 12:55:29",http://creativecommons.org/licenses/by-nc/3.0/,,,urn:uuid:49780732-3411-45d0-9f61-25e87e4bef57,http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287


1. Icaro - develop a method to detect duplicates automatically by grouping records using a combination of fields like: collectionDate, scientificName, accessionId  or catalogNumber (?). Trail-and-error or exploratory approach / From there, we can refine. 

2. Michael - Another example of duplicates that shared collection data, and scientific name, but not same occurrence. If the catalog 
  Michael confused catalog number with collector number 

3. Jorrit - how to measure to accuracy / precision of the duplicate detection / linking algorithm? 

4. Icaro - that depends on the definition of a duplicate or a link. 

5. Jorrit - 

6. Icaro - We'd need to extract the candidates, then the human would decide yes/no on duplicates (= detection of false positives) 

7. Michael - build a test dataset

8. Icaro - statistically select random candidates from a set of records that are somewhat similar. Derived quality metrics from that.

next steps:
 
UFL should get access to all data. 
We need a way to convert dwca into flat files. (Jorrit to share prior work on this)
Start doing data experiment