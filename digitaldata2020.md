for submission to Digital Data Conference, oral presentation or presentation + discussion ?

# Venue
https://www.idigbio.org/content/digital-data-2020-harnessing-data-revolution-and-amplifying-collections-biodiversity

# Topics
Topics: The 2020 conference hopes to attract an increased number of presentations focusing on the use of digitized specimen data and big data analytics, conservation and use of digital specimen data, and the use of virtual collection objects.

# Deadline
24 April 2020

## Abstract #1

### Status
Submitted as "presentation + 30 min discussion" by Jorrit on 23 April 2020

### Title
Reliable dataset identifiers are essential building blocks for reproducible research

### Type
Oral presentation, Discussion

### Authors
Jorrit Poelen, Michael Elliott, Jose Fortes

### Abstract

Despite increased use of digital biodiversity data in research, reliable methods to identify datasets are not widely adopted. While commonly used location-based dataset identifiers such as URLs help to easily download data today, additional identification schemes are needed to ensure long term access to datasets.

We propose to augment existing location- and DOI-based identification schemes with cryptographic content-based identifiers. These content-based identifiers can be calculated from the datasets themselves using available cryptographic hashing algorithms (e.g., sha256). These algorithms take only the digital content as input to generate a unique identifier without needing a centralized identification administration. The use of content-based identifiers is not new, but a re-application of change management techniques used in the popular version control system "git".

We show how content-based identifiers can be used to version datasets, to track the dataset locations, to monitor their reliability, and to efficiently detect dataset changes. We discuss the results of using our approach on datasets registered in GBIF and iDigBio from Sept 2018 to May 2020. Also, we propose how reliable, decentralized, dataset indexing and archiving systems can be devised. Lastly, we outline a modification to existing data citation practices to help work towards more reproducible and reusable research workflows.

## Abstract #2

### Status
Submitted by Jorrit on 23 April 2020

### Title
Reliable data use in R

### Type
Oral presentation, Discussion

### Authors
Jorrit Poelen, Carl Boettiger

### Abstract

As R is becoming a standard research tool, a basic question remains: how to reliably reference data used in R programs? 

Almost any R user can sympathize with the problems of having local paths (e.g., read.csv("path/to/file.csv") ), and that URLs aren't much better (or worse when bandwidth is limiting). R developers have largely sidestepped this problem by packaging the data in the code, which has made datasets like "iris" and "mcars" famous. However, this approach is of little help to any real-world data.

With help of code examples and R package "contentid", we show how to write R code that is agnostic to the location of data, works with local / remote data, and ensures that the requested data is used.

