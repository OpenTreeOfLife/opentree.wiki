The Open Tree of Life APIs include services to access the following types of data:
* **synthetic tree**: the single binary draft tree of life that is a combination of the source trees and the opentree reference taxonomy
* **taxonomy**: the opentree taxonomy (OTT), as well as lists of synonyms and homonyms
* **source trees**: organized into studies, where a single study can include multiple trees

## Synthetic tree methods
### Get complete subtree descended from an internal nodes
### Get subtree pruned to only those taxa in a list

## Taxonomy methods
### Get posssible OTT IDs for taxon name

## Source tree methods
Access to input trees: Code for an API for the OpenTree treestore is in [this Github repository](https://github.com/OpenTreeOfLife/phylesystem-api). It currently uses a Git repository of NexSON files as the central datastore, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem). We also have a study index in neo4j that provides methods that search across studies. 

### Return list of all studies
### Return a single study
### Return the studies that include specific OTT IDs
### Get list of input trees for the synthetic tree


