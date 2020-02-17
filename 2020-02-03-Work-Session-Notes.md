Previous Notes https://github.com/bio-linker/organization/wiki/2020-01-27-Work-Session-Notes 

## Worksession 3 Feb 2020 / 14:00 EST

Michael / Jorrit

Agenda:
  1. define digital specimen object references / and define digital specimen object
  2. GloBI parasite tracker connection (e.g., associated parasite-host specimen) - use case 

Action items:

1. (Michael) suggest improvements the data publication readme. 
2. (Michael) find example in provenance log speak that describes a dataset that changes both content and URL and connect this to the added benefits of having a NSid registry. 
3. (Michael) make a draft figure similar to the NSid figure (page 11. of whitepaper) that shows the current Preston provenance model, taking into account that datasets are collections of digital specimen objects and that a single digital specimen object can be seen as a dataset with only one record. 
4. (Jorrit) look for journals to resubmit our paper to

Notes:

(Jorrit) suggest to discuss journal to submit to in Wednesday meeting - I'll have a look around where biodiversity informatics folk publish in these days.

(Jorrit) just replied to a tweet - https://twitter.com/jhpoelen/status/1221840818748547072 . 

(Michael) might be helpful to improve the data publication descriptions to help reader understand how the preston data. .

(Jorrit) see also https://discourse.gbif.org/t/toward-reliable-biodiversity-dataset-references/1637/7 

(Jorrit) for example parasite-host dataset, see https://github.com/globalbioticinteractions/ummzi . 

(Jorrit) e.g.,  a parasite with catalog number UMMZI-156739 with taxonomic name Orchopeas leucopus (rodent flea)  was extracted from a host with catalog number UMMZ 53454 et al.  with taxonomic name Peromyscus maniculatus gracilis (deer mouse aka mouse on stilts). 

(Michael ) how would this translate into the NSid / digital specimen object concepts? 

(Jorrit) now we need a narrative and definition for NSId / Digital Specimen object. 

(Michael) definition of digital specimen object   ("The value of Natural Science Identifiers (NSId) to widen access to natural science collections") is related to "extended specimen"; the paper's defines "a digital specimen represents a physical specimen and links to data about that specimen" which includes 3 layers; Michael's sketchy interpretation:
- 1st layer: NSId (or other identifiers) and references to associated data <--- digital specimen
- 2nd layer: related data 
- 3rd layer: whatever references those data make

NSid is intended to be an archor to reference a digital specimen object. The motivation is to bridge the gap between digital specimen data an associated physical specimen. So, a digital specimen object can exist without a NSid, but an NSid is meaningless without an associated digital specimen object. A NSid is associated with one and only one digital specimen object. An NSid is managed by one and only one NSId registry affilated organization. This organization manages both the associated data (role as data repository) and the landing page that the NSid should resolve to (role as a web portal). The NSid registry is managed by one and only one umbrella organization. This NSid umbrella corp. is maintaining a registry that redirects NSid requests to the affilated member organization. This umbrella corp also manages the affilated member organization memberships. Said to solve the social-economical issues related to identifiers because it did so with DOI schemes. The umbrella corp brings people together and also organizes the funds needed to keep this architecture operational.

The main difference with NSid and a DOI is that it applies to a specific kind of digital object, namely a digital *specimen* object. 

(Jorrit) Why introduce a NSid in addition to DOIs? It seems that DOis already satisfy the requirements for NSids . So, in context of our work, NSids, DOIs and URLs can be used interchangeably. 

(Michael) the argument for NSId is that other domains have it, so why not natural sciences? 

(Jorrit) so, NSids are proposed to have a kind of DOI with a context (e.g., specimen / natural science) baked in. In this sense, a NSId can be seen as a DOI with a different prefix (e.g.. 20. instead of 10. )? with such prefix, you can have a rule saying any id that start with "20." related to something that occurred in nature.  NSid seems more of a political than a technological solution . 

(Jorrit) narrative: Barry and Erika have maintained a collection of parasites at University of Michigan since the 1970s. They use a combination of institution code, collection codes and catalog number to related digital specimen records to their physical counterparts (specimen). Barry and Erika are asked to register their specimen with the international NSid consortium. In order to do so, the university of michigan applied for membership with the NSid consortium and hires some software engineers to setup a server to handle directed NSid requests. Now, Barry and Erica work with the recently hired software engineers to figure out a mapping from the current identification schema to a NSId. Once the mapping has been created, an NSId is minted and registered for each and every parasite specimen in their collection. Upon registration, researchers from all over the world can resolve an NSId related to Barry/Erika collection by asking the NSid registry to redirect a NSId as long as the University of Michigan pays their bills and keeps the software engineers on staff. Barry and Erika are not yet using the NSids internally in their collection management system, but are maintaining the links from their collection managemnt system to NSIds. On transferring a physical specimen from University of Michigan to, lets say, the Field Museum, the NSid is somehow transfered to a different institution without changing the NSid. This means that the registrant prefix of the NSId is not allowed to change (e.g., University of Michigan has a specific prefix) and that University of Michigan is now responsible for redirecting a directed NSId. Alternatively, the central NSid registry keeps a specimen-by-specimen direct table so that hosting institutions can be assigned on the specimen level. 

(Michael) Whatever the tecnical implementation will end up being, it'll be driven by the global stakeholders. 

(Jorrit) How does the NSid fits in to our scheme of reliable references ? 

(Michael) How does the digital specimen / NSid and the associations that it references that have been assigned to it related to our scheme of reliable references? How do we reliably reference digital specimen object versions ?

(Jorrit) Because the NSid registry is said to contain associations with related specimen data, a reliable reference to a digital specimen object would be a record of a sampling of that data and resolve content mentioned in the digital registry.

(Michael) So we'd be versioning the metadata or associations to data. Need to ensure that we also version the resolved content of any unreliable references related to the associations. 

(Jorrit) So, in effect, reliable versions of digital specimen objects can be created by crawling NSid registry and resolve all related data references. So, the registry offer a snapshot of the current state of a NSid and associated dgital specimen object. The Preston archive (or similar) offers a historic reocrd of NSid and associated digital specimen object.

(Michael) Question: NSid paper talks about specimen objects linking to images, tissue samples, dna sequences? Are these images, samples, sequences part of GBIF networks? 

(Jorrit) Some GBIF records contains references to image, sample and sequences. 

(Michael) perhaps the different between our previous work (e.g., toward reliable dataset references) and this future work is that we'd keep of individual digital specimen object instead of collections of digital specimen objects. The other difference that the data is expected to be accessed in a slightly different way (e.g., not RSS feeds / DwC-A URLs, but some other mechanism).

(Jorrit) In addition to taking a Preston crawl approach, the registries themselves can keep track of the reliable version histories by generating provenance logs and referring to them using reliable references (e.g., hash-uris ) . But still, you'd want to make sure that the provenance logs are distributed and de-coupled from a specific internet location to facilitate continued access by decentralization.

(Jorrit) idea - use the NSid concept to easily access and resolve provenance logs. Let's say, a registry points to the most recent version of the digital specimen object using a hash-uri. Then, clients / researchers can resolve the complete history of a digital specimen object by traversing the provenance log history. This provenance log history would provide a trusted source of the hosting instutions perspective on the associated digital specimen object.

(Michael) Would the NSid be referenced inside a provenance log? 

(Jorrit) Yes. 

(Michael) Having an NSid fixes the issue where the dataset and URL change. When dataset get moved to a different location (URL), the old location is no longer tracked. 

(Jorrit) How can best package our current understanding of how digital specimen objects, NSId related to our upcoming paper "Toward reliable biodiversity digital specimen object references" ? 

(Michael) best to speak in context of the unlabed figure (page 11. of the NSId whitepaper) - ID in the middle and the refences pointing out. What happens when a reference is added / deleted / changed? What happens when the data that is being referenced changes?  
