Most of these definitions come straight from “Specimens as research objects: reconciliation across distributed repositories to enable metadata propagation” (Nicolson - https://arxiv.org/pdf/1809.07725.pdf) and address the problem of metadata records for duplicate specimens appearing unlinked in aggregated datasets. One practical consequence of undetected duplicate specimens is inflated specimen number estimates.

* **Duplicate specimens** - specimens from the same collection event; may be from the same or separate individuals; each duplicate specimen is its own physical sample
* **Type specimen** - “one specimen is chosen as a physical representation of the [scientific name]”; all duplicates of the chosen specimen (which may be distributed across remote locations) are also considered type specimens
* **Records of duplicate specimens** - refer to different duplicates of the same collection event and are dubbed “co-occurrences”
  * These are fine as long as they are linked by metadata references
  * Should all have the same record number, event date, and collector name
  * Record metadata is created independently from records for the other duplicate specimens; this leads to divergent record metadata, e.g. classification, species name, type status, georeferences, images
* **Duplicate records** - refer to the same physical specimen (duplicate or otherwise); examples include:
  1. Two literally identical records
  1. Two records that are duplicates but are not literally identical (like different versions of a single record)
  1. Duplicate records that contains overlapping information where one might contain a subset of the other.

Nicolson et al. detect records of duplicate specimens by matching the triple <recordNumber, eventDate, recordedBy>, then determine confidence in the detection by comparing the countryCode, order, and family fields. Only records with 100% confidence (perfect string matches) in these three fields are considered duplicates. The paper does **not** address duplicate records.

An example of related records:
  1. http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7862724
  2. http://swbiodiversity.org/seinet/collections/individual/index.php?occid=13184287
  3. http://swbiodiversity.org/seinet/collections/individual/index.php?occid=7254368