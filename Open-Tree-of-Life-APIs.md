The Open Tree of Life APIs include services to access the following types of data:
* synthetic tree: the single binary draft tree of life that is a combination of the source trees and the opentree reference taxonomy
* taxonomy: the opentree reference taxonomy, as well as lists of synonyms and homonyms
* source trees: a set of phylogenetic studies. Each study can include multiple trees. The set of trees incorporated into the synthetic tree are a fully-curated subset of the full list of source trees. 

## Synthetic tree methods
## Taxonomy methods

Questions from Mark that need to be addressed, some of these may need to be propagated into github issues and associated updates to the software before they can be addressed here:

1. Do we need a get_OTT_version method in taxomachine?
2. contextQueryForNames args are a bit confusing
3. do we want an "includeDubious" for autocompleteBoxQuery ?
4. What is the use case for getContextForNames
5. Is there a use case for getNodeIDJSONFromName if we don't support CQL?
6. Is there any significance to the order of return for autocompleteBoxQuery ?
7. Is the "name" in the autocompleteBoxQuery return the uniqname from
OTT or name?

## Source tree methods
Access to input trees: An implementation of an OpenTree API is being developed in [this Github repository](https://github.com/OpenTreeOfLife/api.opentreeoflife.org). It currently uses a Git repository of NexSON files as the central datastore, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem).

[API Documentation](https://github.com/OpenTreeOfLife/api.opentreeoflife.org/blob/master/docs/README.md)


