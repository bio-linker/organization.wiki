Use Case - Linking Literature to Specimen

Also see https://pad.carpentries.org/specimen-citation 

Actors - Journal, Dataset Registry, Specimen Hosting Institution, Collection Manager, Grant Organization, Grant Writer, Dataset User

A grant writer compiles a list of papers that cited specimen of their collection. This citation list is used to convince a grant organization of the relevance of a specimen collection. Specimens tend to be cited by some combination of the Institution Code, Collection Code and Catalog Number of the specimen in the collection. Generally, dataset providers are cited in the publication, rather than the individual collections the datasets are coming from. This creates an issue for collection managers who have to hunt to find the  papers that cite their specific specimens.

1. A collection managed registers the specimen collections with iDigBio and GBIF as in one or more datasets. On registration with GBIF, the datasets are assigned a unique identifier (UUID) and a DOI. 

2. On registering and indexing a datasets, dataset users get access to GBIF-annotated versions of the datasets via occurrence downloads. For each download, a unique query/download DOI is created. In addition, a list of dataset DOIs is associated with the download DOI. No guarantees are made by GBIF to retain the resulting occurrence download file. This means that the individual records selected from the 

3. Downloaded datasets from GBIF contain specimens from many collections and GBIF data publishers. Data publishers are often not specific museums or collections, but aggregations of specimens from multiple collections. An example of this is the Consortium of California Herbaria (https://www.gbif.org/dataset/4fa894f4-b6c6-4ec0-b816-9bb03b3ca106) which publishes specimen data to GBIF from many herbaria throughout California. GBIF tracks which publishers the individual data records come from, but not the individual collections

