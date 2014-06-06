The Open Tree of Life APIs include services to access the following types of data:

* **[synthetic tree](#synthetic-tree-methods)**: the single binary draft tree of life that is a combination of the source trees and the opentree reference taxonomy
* **[taxonomy](#taxonomy-methods)**: the opentree taxonomy (OTT), as well as lists of synonyms and homonyms
* **[source trees](#source-tree-methods)**: organized into studies, where a single study can include multiple trees

The base URL for all services (including current API version):

	http://api.opentreeoflife.org/v1

## Caveats
* this is the base list of methods to generate ideas for a September 2014 hackathon. We hope that that event will generate ideas (and code!) for additions and improvement
* the Open Tree APIs are in heavy development. Future version will certainly add new methods, change method parameters, and change return values, but we aim to maintain documented behaviour of v1 methods.  
* the JSON return values are not consistent between software components. We are working to standardize on the documented [NexSON](http://purl.org/opentree/nexson) format.  

## Synthetic tree methods
These methods require OTT (Open Tree Taxonomy) IDs, not names. See [taxonomy methods](#taxonomy) for getting OTT IDs from names.

* Get complete subtree below node
* get pruned subtree for taxon list
* get list of studies in synthetic tree

| URL                                 | Verb   | Summary                 | Parameters | Notes |
| ------------------------------------|--------|-------------------------|------------|-------|
| `/study/{STUDYID}`                  | GET    | Get NexSON for `STUDYID` |      |     |
| `/getDraftTreeForOttolID`           | POST   | Get subtree descended from internal node | treeID, format, maxDepth, subtreeNodeID | |
| `/getSyntheticTree` | POST | ??? | ??? | |
| `/getSourceTreeIDs` | POST | ??? | ??? | Get list of studies in synthetic tree | |


## <a name="taxonomy"></a>Taxonomy methods

* Get posssible OTT IDs for taxon name
* 

| URL                                     | Verb   | Summary                | Parameters | Notes |
| ----------------------------------------|--------|------------------------|-------|------|
| `/contextQueryForNames` | ??? |  | contextName, idInts, idStrings, includeDubious, names, queryString |


## Source tree methods
Access to input trees: Code for an API for the OpenTree treestore is in [this Github repository](https://github.com/OpenTreeOfLife/phylesystem-api). It currently uses a Git repository of NexSON files as the central datastore, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem). We also have a study index in neo4j that provides methods that search across studies. 

* Return list of all studies
* Return a single study
* Return the studies that include specific OTT IDs
* Get list of input trees for the synthetic tree

| URL                                     | Verb   | Summary                | Parameters | Notes |
| ----------------------------------------|--------|------------------------|-------|-------|
| `/study/{STUDYID}`                  | GET    | Get NexSON for `STUDYID` | | |
| `/findAllStudies`                   | ????   | Returns study IDs for studies matching query |  ???? | 

## Parameters

