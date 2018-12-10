This page contains notes on existing methods to detect changes in DarwinCore archives. 

## GBIF 

On crawling darwin core archives, the individual occurrence records (aka fragments) are checked against the existing GBIF occurrence store. 

Steps:
1. retrieve external fragment from a dataset with a specific uuid. 
2. extract DWCA triplet (institutionCode/collectionCode/catalogNumber) and occurrenceId  from fragment (see https://github.com/gbif/occurrence/blob/477474539cd7660cc920bbf25c88f8dfce5e4748/occurrence-processor/src/main/java/org/gbif/occurrence/processor/FragmentProcessor.java#L139 and https://github.com/gbif/occurrence/blob/2e9877709a77fda2f79ae6044f579cbb61b4ef78/occurrence-processor/src/main/java/org/gbif/occurrence/processor/parsing/JsonFragmentParser.java#L134 )
3. attempt to retrieve existing records from GBIF's data store by identifiers (https://github.com/gbif/occurrence/blob/477474539cd7660cc920bbf25c88f8dfce5e4748/occurrence-processor/src/main/java/org/gbif/occurrence/processor/FragmentProcessor.java#L180 )
4. if a record already exists associated with the dataset uuid, compare the persisted "datahash" with the datahash of the incoming occurrence fragment (see https://github.com/gbif/occurrence/blob/477474539cd7660cc920bbf25c88f8dfce5e4748/occurrence-processor/src/main/java/org/gbif/occurrence/processor/FragmentProcessor.java#L251 ). The data hash appears to be the MD5 sum of the serialized version of a xml of json representation of a dwca record. DwCA records are parsed https://github.com/gbif/crawler/blob/38c89fb22bd238925e7e1555d6b85908e3659715/crawler-cli/src/main/java/org/gbif/crawler/dwca/fragmenter/DwcaFragmenterService.java#L231 and serialized to json using https://github.com/gbif/crawler/blob/31da429964f38013b347b22a7de49a1c83277305/crawler-cli/src/main/java/org/gbif/crawler/dwca/fragmenter/StarRecordSerializer.java#L90 relying on that the json library does not change the way the json is serialized . https://github.com/gbif/crawler/blob/31da429964f38013b347b22a7de49a1c83277305/crawler-cli/src/main/java/org/gbif/crawler/dwca/fragmenter/StarRecordSerializer.java#L26 .  

## iDigBio

iDigBio uses ```etags```, sha1 hashes of a json representation to detect changes in darwin core records. E.g., https://github.com/iDigBio/idb-backend/blob/47b7eca9f4ee56723c8d9ddb1ed51bdcaa8a2751/idb/helpers/etags.py#L6 . The detection of updates is done at https://github.com/iDigBio/idb-backend/blob/9221e9fd044527657dbdede3954fcf379c614e37/idigbio_ingestion/db_check.py#L238 . 

More details needed to fully understand the diff strategy used. Opened https://github.com/iDigBio/idb-backend/issues/42 to discover existing documentation.
