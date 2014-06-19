The Open Tree of Life APIs include services to access the following types of data:

* **[synthetic tree](#synthetic-tree-methods)**: the single binary draft tree of life that is a combination of the source trees and the opentree reference taxonomy
* **[taxonomy](#taxonomy-methods)**: the opentree taxonomy (OTT), as well as lists of synonyms and homonyms
* **[source trees](#source-tree-methods)**: organized into studies, where a single study can include multiple trees

The base URL for all services:

	http://api.opentreeoflife.org/

**Caveats**

* this doc includes the base list of methods to generate projects for a September 2014 hackathon. We hope that that event will generate ideas (and code!) for additions and improvement
* the Open Tree APIs are in heavy development. Future version will certainly add new methods, change method parameters, and change return values, but we aim to maintain documented behaviour of v1 methods.  
* the JSON return values are not consistent between software components. We are working to standardize on the documented [NexSON](http://purl.org/opentree/nexson) format.  
* [neo4j](http://neo4j.org) implements POST for some methods that really should be GET.  

**Questions / Comments**

If you have questions, or have a problem with any of these methods, please leave an issue in the [feedback issue tracker](https://github.com/OpenTreeOfLife/feedback/issues). 

## Synthetic tree methods
These methods require OTT (Open Tree Taxonomy) IDs, not names. See [taxonomy methods](#taxonomy) for methods to get OTT IDs from names. Detailed descriptions below the summary table. 

| URL                                 | Verb   | Summary   |              
|--------------------------------|--------|----------------------|--------| 
| `/getSyntheticTree` | POST | Returns subtree of synthetic tree starting from specified node |
| `/getDraftTreeSubtreeForNodes`           | POST   | Get pruned subtree descended for list of taxa |  
| `/getSynthesisSourceList` | POST | Get list of inputs to the synthetic tree |  


### Get complete subtree below node

    POST    /treemachine/v1/getSyntheticTree
 
Returns a subtree from the specified synthetic tree, in the desired format ('newick' or 'arguson'). If format is "newick" then return JSON will have two fields: "newick" and "treeID". If format = "arguson" then the return object will be the form of JSON expected by the [argus tree viewer](https://github.com/OpenTreeOfLife/opentree/blob/master/argus-json-notes.txt).

_**N.B.** The next version of this method will implement a limit on the total number of nodes in the subtree._

Parameter treeID = id of the parent synthetic tree (string); defaults to current synthetic tree

Parameter format = desired format, either "arguson" or "newick" (string); defaults to arguson

Parameter maxDepth = desired depth of subtree, i.e. max number of edges between the leaves and root node. A negative number means no limit will be applied. The default value is 5. (integer)

Parameter subtreeNodeID = starting/root node for returned subtree (string); defaults to root of synthetic tree ('cellular organisms')

*Example:*

    $ curl -X POST http://api.opentreeoflife.org/treemachine/v1/getSyntheticTree -H "content-type:application/json" -d '{"treeID":"otol.draft.22", "format":"arguson", "maxDepth":"3", "subtreeNodeID":"3534540"}'

### Get pruned subtree for taxon list

    POST    /treemachine/v1/getDraftTreeSubtreeForNodes

Returns a JSON object with two properties:
  * `found_nodes` is a list of node identifiers found, and
  * `subtree` will hold a Newick representation of the synthetic tree with tips corresponding to the set of nodes identified by the query input. Branch lengths may be arbitrary, and the leaf labels of the tree will be taxonomic names

Accepts either OTT ids (external use) or treemachine node ids (internal use) as input.

Parameter nodeIds = array of node ids

Parameter ottIds = array of OTT ids

*Example:*

    $ curl -X POST http://api.opentreeoflife.org/treemachine/v1/getDraftTreeSubtreeForNodes -H "content-type:application/json" -d '{"ottIds":[515698,515712,149491,876340,505091,840022,692350,451182,301424,876348,515698,1045579,267484,128308,380453,678579,883864,863991,3898562,23821,673540,122251,106729,1084532,541659]}'

### Get list of inputs to synthetic tree

    POST    /treemachine/v1/getSynthesisSourceList

Returns all inputs that contributed to the synthetic tree as array of [studyID_treeID]: 

    [ "244_3855", "2879_6674", "2878_6673", "412_2166", "2827_6577", ..., "2849_6615", "taxonomy" ]

In v1 of the API, this will have the tree specifiers parsed out as { “study”: “244”, “tree”:”3855” } or something similar to that.


*Example:*

    $ curl -X POST http://api.opentreeoflife.org/treemachine/v1/getSynthesisSourceList



## <a name="taxonomy"></a>Taxonomy methods


| URL                                        | Verb   | Summary                | 
| -------------------------------------------|--------|------------------------|
| `/taxomachine/v1/autocompleteBoxQuery` | POST | Returns possible matches for a taxon name | 

### Get possible OTT IDs for taxon name

    POST    /taxomachine/v1/autocompleteBoxQuery

*Example:*

    $ curl -X POST http://api.opentreeoflife.org/taxomachine/v1/autocompleteBoxQuery -H "content-type:application/json" -d '{"queryString":"Endoxyla","contextName":"All life"}' 
    
Returns JSON of possible matches:

```
[
	{ 
		"ottId" : 1098009, 
		"nodeId" : 1590418, 
		"exact" : false, 
		"name" : "Endoxyla (genus in family Cossidae)", 
		"higher" : true 
	}, 
	{ 
		"ottId" : 4054899, 
		"nodeId" : 149672, 
		"exact" : false, 
		"name" : "Endoxyla (if:1813,ncbi:1289957,gbif:2572474)", 
		"higher" : true 
	}, 
	{ 
		"ottId" : 429888, 
		"nodeId" : 149744, 
		"exact" : false, 
		"name" : "Endoxyla (ncbi:255778)", 
		"higher" : true 
	}
] 
```

## Source tree methods
OpenTree uses a Git repository of NexSON files as the central datastore, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem). Code for an API for the OpenTree treestore is in [this Github repository](https://github.com/OpenTreeOfLife/phylesystem-api) and there is detailed [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md). We also have a study index in neo4j that provides methods that search across studies. 

| URL                                     | Verb   | Summary                |  
| ----------------------------------------|--------|------------------------|
| `/phylesystem/v1/study`                  | GET    | Return a single study ID |
| `/phylesystem/v1/study_list`                   | GET   | Returns list of all studies |  

### Return list of all studies

    GET /phylesystem/v1/study_list
    
Returns array of study IDs.

*Example:*

    $ curl -L http://api.opentreeoflife.org/phylesystem/v1/study_list  
    
### Return a single study

    GET     /phylesystem/v1/study
    
Given a studyID, return a JSON object. The "data" property of that
object will hold the [NexSON](http://purl.org/opentree/nexson) of that study. 
More detailed documentation of the possible arguments and return values are at [phylesystem-api/docs/README.md](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md#fetch-a-study)

*Example:*

    $ curl -L http://api.opentreeoflife.org/phylesystem/v1/study/pg_719


## Other API docs
The following links provide information about ongoing development: methods being tested, developed or discussed.  

* [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md)
* [list of neo4j methods](https://github.com/OpenTreeOfLife/opentree/blob/master/neo4j_services_docs.md)
* [Python library for interacting with OpenTree APIs](https://github.com/OpenTreeOfLife/peyotl)
* [Overview of methods used internally between OpenTree components](https://github.com/OpenTreeOfLife/phylesystem-api/wiki/overview-of-open-tree-of-life-api-calls)

If you have questions or feedback, leave an [issue on GitHub](https://github.com/OpenTreeOfLife/feedback/issues) or join us on IRC on the #opentreeoflife channel on [Freenode](http://freenode.net/). 
