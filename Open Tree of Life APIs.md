**Warning: this is a draft version undergoing heavy revision on the week of September 8, 2014**

This documentation describes version 2.0 of the Open Tree of Life APIs. There is also documentation for [version 1.0](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs-V1), which is still active but may be deprecated in the future.  

The Open Tree of Life APIs include services to access the following types of data:

* **[tree of life](#tree-of-life-methods)**: the single binary draft tree of life that is a combination of the source trees and the opentree reference taxonomy
* **[graph database](#graph-database-methods)**: the neo4j graph database used to build the synthetic tree; contains additional nodes and edges (from taxonomy & source trees) that are not in the synthetic tree
* **[tnrs](#tnrs)**: methods for resolving taxonomic names
* **[taxonomy](#taxonomy-methods)**: the opentree taxonomy (OTT), which is a synthesis of different input taxonomies
* **[source trees](#source-tree-methods)**: organized into studies, where a single study can include multiple trees

The base URL for all services:

	http://api.opentreeoflife.org/v2

**Caveats**

* the JSON return values are not consistent between software components. We are working to standardize on the documented [NexSON](http://purl.org/opentree/nexson) format.  
* [neo4j](http://neo4j.org) implements POST for some methods that really should be GET.  

**Questions / Comments**

If you have questions, or have a problem with any of these methods, please leave an issue in the [feedback issue tracker](https://github.com/OpenTreeOfLife/feedback/issues). 

## Tree of life methods
These methods require OTT (Open Tree Taxonomy) IDs, not names. See [tnrs](#tnrs) for methods to get OTT IDs from names. Detailed descriptions below the summary table. 

| URL                                 | Verb   | Summary   |              
|--------------------------------|--------|----------------------|--------| 
| `/tree_of_life/about` | POST | Returns information about the draft tree of life: list of source trees, taxonomy version, date constructed |
| `/tree_of_life/subtree` | POST | Return a complete subtree descended from a specified node |
| `/tree_of_life/induced_subtree` | POST   | Get pruned subtree  for list of taxa |  
| `/tree_of_life/mrca` | POST | Return the most recent common ancestor of a set of nodes in the tree of life |  


### Get complete subtree below node

    POST    /tree_of_life/subtree
 
Returns a subtree from the specified synthetic tree, in the desired format ('newick' or 'arguson'). If format is "newick" then return JSON will have two fields: "newick" and "treeID". If format = "arguson" then the return object will be the form of JSON expected by the [argus tree viewer](https://github.com/OpenTreeOfLife/opentree/blob/master/argus-json-notes.txt).

_**N.B.** The next version of this method will implement a limit on the total number of nodes in the subtree._

Parameter treeID = id of the parent synthetic tree (string); defaults to current synthetic tree

Parameter format = desired format, either "arguson" or "newick" (string); defaults to arguson

Parameter maxDepth = desired depth of subtree, i.e. max number of edges between the leaves and root node. A negative number means no limit will be applied. The default value is 5. (integer)

Parameter subtreeNodeID = starting/root node for returned subtree (string); defaults to root of synthetic tree ('cellular organisms')

*Example:*

    $ curl -X POST http://api.opentreeoflife.org/treemachine/v1/getSyntheticTree -H "content-type:application/json" -d '{"treeID":"otol.draft.22", "format":"arguson", "maxDepth":"3", "subtreeNodeID":"3534540"}'

### Get pruned subtree for taxon list

    POST    /tree_of_life/induced_subtree

Returns a JSON object with two properties:
  * `found_nodes` is a list of node identifiers found, and
  * `subtree` will hold a Newick representation of the synthetic tree with tips corresponding to the set of nodes identified by the query input. Branch lengths may be arbitrary, and the leaf labels of the tree will be taxonomic names

Accepts either OTT ids (external use) or treemachine node ids (internal use) as input.

Parameter nodeIds = array of node ids

Parameter ottIds = array of OTT ids

*Example:*

    $ curl -X POST http://api.opentreeoflife.org/treemachine/v1/getDraftTreeSubtreeForNodes -H "content-type:application/json" -d '{"ottIds":[515698,515712,149491,876340,505091,840022,692350,451182,301424,876348,515698,1045579,267484,128308,380453,678579,883864,863991,3898562,23821,673540,122251,106729,1084532,541659]}'

### Get information about the synthetic tree

    POST    /tree_of_life/about

Returns all inputs that contributed to the synthetic tree as array of [studyID_treeID]: 

    [ "244_3855", "2879_6674", "2878_6673", "412_2166", "2827_6577", ..., "2849_6615", "taxonomy" ]

In v1 of the API, this will have the tree specifiers parsed out as { “study”: “244”, “tree”:”3855” } or something similar to that.


*Example:*

    $ curl -X POST http://api.opentreeoflife.org/treemachine/v1/getSynthesisSourceList

## <a name="graph"></a>Graph database methods

When we construct the tree of life, we load the taxonomy and input trees (a subset of the trees in the study database) into a neo4j graph database. Due to conflict between trees and taxonomy and the fact that the tree of life is binary, the graph contains nodes and edges not in the tree of life. These methods access the full graph database. 

| URL                                        | Verb   | Summary                | 
| -------------------------------------------|--------|------------------------|
| /graph/about | POST | Get information about the graph, including a list of source trees stored within it and the taxonomy version |
| /graph/source_tree | POST | Return the source tree from the graph |
| /graph/node_info | POST | Return information about any node in the graph |

### Get information about the graph

	POST /graph/about
	
### Get a source tree from the graph

	POST /graph/source_tree
	
Source trees undergo some modification upon import (e.g. removing tips not mapped to taxonomy, removing duplicate tips). This methods returns the version of the tree in the graph database. 

### Get information about a node in the graph

	POST /graph/node_info

Given a node id or an ott id, return information about the corresponding node in the graph, including whether or not it is in the draft tree, what taxonomic information applies (if any), and what source trees support this node. In the future, will also return the list of source trees that do not support the node as well.

## <a name="tnrs"></a>TNRS methods

Methods for resolving taxonomic names, including finding synonyms / honomyms and translating names into Open Tree Taxonomy (OTT) identifiers. Can use context (i.e. "search only plants" to improve accuracy and performance).


| URL                                        | Verb   | Summary                | 
| -------------------------------------------|--------|------------------------|
| `/tnrs/match_names` | POST | Returns a list of potential matches to known taxonomic names; includes OTT ids in return. |
| `/tnrs/autocomplete_name` | POST | Given the beginning of a taxonomic name, return a list of potential matches. Designed explicitly for autocomplete box in the user-interface; should not be used for other purposes |
| `/tnrs/contexts` | POST | Return a list of pre-defined taxonomic contexts (i.e. clades), which can be used to limit the scope of tnrs queries |
| `/tnrs/infer_context` | POST | Return a taxonomic context (one of a set of predefined clades that can be used to limit the scope of tnrs queries), given a list of taxonomic names | 

### Return matches for taxon names using taxonomic contexts (to disambiguate names)

    POST    /taxomachine/v1/contextQueryForNames

Accepts one or more taxonomic names and returns information about potential matches for these names to known taxa in OTT. This service uses taxonomic contexts to disambiguate homonyms and misspelled names. Taxonomic contexts are taxonomically uncontested clades that have been designated for use as contexts. A context may be specified using the ```contextName``` parameter, or if not specified then it will be inferred as the shallowest taxonomic context that contains all the unambiguous names in the input set. A name is considered unambiguous if it is not a synonym and has only one exact match to any taxon name in OTT. Once a context has been identified (either specified or by inference), all taxon name matches will performed only against taxa within that context.

For a list of available taxonomic contexts, see the getContexts service. 

*Example:*

    curl -X POST http://api.opentreeoflife.org/taxomachine/v1/contextQueryForNames -H "content-type:application/json" -d '{"names":["Aster","Symphyotrichum","Erigeron","Campanula","Barnadesia"]}' 

Returns JSON containing search parameters and possible matches to names.

```json
{
  "context" : "Asterids",
  "unmatched_name_ids" : [ ],
  "governing_code" : "ICBN",
  "matched_name_ids" : [ "Barnadesia", "Campanula", "Erigeron", "Aster", "Symphyotrichum" ],
  "unambiguous_name_ids" : [ "Barnadesia", "Campanula", "Erigeron", "Aster", "Symphyotrichum" ],
  "results" : [ {
    "id" : "Barnadesia",
    "matches" : [ {
      "dubious_name" : false,
      "is_synonym" : false,
      "flags" : [ ],
      "is_perfect_match" : true,
      "search_string" : "barnadesia",
      "score" : 1.0,
      "is_approximate_match" : false,
      "is_homonym" : false,
      "matched_ott_id" : 515698,
      "matched_node_id" : 3216888,
      "rank" : "",
      "matched_name" : "Barnadesia",
      "unique_name" : "Barnadesia",
      "nomenclature_code" : "ICBN",
      "synonym_or_homonym_status" : "known",
      "parent_name" : "Barnadesioideae",
      "source_name" : "ott"
    } ]
  }, {
    "id" : "Campanula",
    "matches" : [ {
      "dubious_name" : false,
      "is_synonym" : false,
      "flags" : [ ],
      "is_perfect_match" : true,
      "search_string" : "campanula",
      "score" : 1.0,
      "is_approximate_match" : false,
      "is_homonym" : false,
      "matched_ott_id" : 590452,
      "matched_node_id" : 3241097,
      "rank" : "",
      "matched_name" : "Campanula",
      "unique_name" : "Campanula",
      "nomenclature_code" : "ICBN",
      "synonym_or_homonym_status" : "known",
      "parent_name" : "Campanulaceae",
      "source_name" : "ott"
    } ]
  }, {
    "id" : "Aster",
    "matches" : [ {
      "dubious_name" : false,
      "is_synonym" : false,
      "flags" : [ ],
      "is_perfect_match" : true,
      "search_string" : "aster",
      "score" : 1.0,
      "is_approximate_match" : false,
      "is_homonym" : false,
      "matched_ott_id" : 409712,
      "matched_node_id" : 3231137,
      "rank" : "",
      "matched_name" : "Aster",
      "unique_name" : "Aster",
      "nomenclature_code" : "ICBN",
      "synonym_or_homonym_status" : "known",
      "parent_name" : "Australasian lineages",
      "source_name" : "ott"
    } ]
  }, {
    "id" : "Erigeron",
    "matches" : [ {
      "dubious_name" : false,
      "is_synonym" : false,
      "flags" : [ ],
      "is_perfect_match" : true,
      "search_string" : "erigeron",
      "score" : 1.0,
      "is_approximate_match" : false,
      "is_homonym" : false,
      "matched_ott_id" : 643717,
      "matched_node_id" : 3233546,
      "rank" : "",
      "matched_name" : "Erigeron",
      "unique_name" : "Erigeron",
      "nomenclature_code" : "ICBN",
      "synonym_or_homonym_status" : "known",
      "parent_name" : "North American clade",
      "source_name" : "ott"
    } ]
  }, {
    "id" : "Symphyotrichum",
    "matches" : [ {
      "dubious_name" : false,
      "is_synonym" : false,
      "flags" : [ ],
      "is_perfect_match" : true,
      "search_string" : "symphyotrichum",
      "score" : 1.0,
      "is_approximate_match" : false,
      "is_homonym" : false,
      "matched_ott_id" : 1058735,
      "matched_node_id" : 3234798,
      "rank" : "",
      "matched_name" : "Symphyotrichum",
      "unique_name" : "Symphyotrichum",
      "nomenclature_code" : "ICBN",
      "synonym_or_homonym_status" : "known",
      "parent_name" : "North American clade",
      "source_name" : "ott"
    } ]
  } ]
}
```

### Infer the taxonomic context for a set of taxon names

    POST    /taxomachine/v1/getContextForNames

Find the least inclusive taxonomic context that includes all the unambiguous names in the input set. Ambiguous names (i.e. names with exact matches to non-homonym taxa) are indicated in results.

*Example:*

    curl -X POST http://api.opentreeoflife.org/taxomachine/v1/getContextForNames -H "content-type:application/json" -d '{"names":["Pan","Homo","Bos","Mus","Bufo"]}'

```json
{
  "context_name" : "Tetrapods",
  "content_rootnode_ott_id" : 229562,
  "ambiguous_names" : [ ]
}
```

### Return the list of available taxonomic contexts

    POST    /taxomachine/v1/getContextsJSON

Returns a list containing all available taxonomic context names (i.e. all the valid input values for the `contextName` fields of other services), organized by group.

*Example:*

    curl -X POST http://api.opentreeoflife.org/taxomachine/v1/getContextsJSON

Returns JSON containing the list of available taxonomic contexts

```json
{
  "FUNGI" : [ "Fungi" ],
  "BACTERIA" : [ "Bacteria" ],
  "LIFE" : [ "All life" ],
  "ANIMALS" : [ "Animals", "Birds", "Tetrapods", "Mammals", "Amphibians", "Vertebrates", "Arthropods", "Molluscs", "Platyhelminthes", "Annelids", "Cnidarians", "Arachnides", "Insects" ],
  "PLANTS" : [ "Land plants", "Hornworts", "Mosses", "Liverworts", "Vascular plants", "Club mosses", "Ferns", "Seed plants", "Flowering plants", "Monocots", "Eudicots", "Asterids", "Rosids" ]
}
```

### Get matches to taxon name prefix

    POST    /taxomachine/v1/autocompleteBoxQuery

Assumes the input is a taxon name that may be incomplete (i.e. the beginning of a taxon name such as "Aste", which would match "Aster", "Asteroidea", "Asteraceae", "Aster laevis", etc.). This service is optimized and (obviously) intended for use with autocomplete boxes on web forms. It should not be used for general purpose TNRS queries against OTT (use contextQueryForNames instead).

*Example:*

    $ curl -X POST http://api.opentreeoflife.org/taxomachine/v1/autocompleteBoxQuery -H "content-type:application/json" -d '{"queryString":"Endoxyla","contextName":"All life"}' 
    
Returns JSON of taxon name matches:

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

## <a name="taxonomy"></a>Taxonomy methods


| URL                                     | Verb   | Summary                |  
| ----------------------------------------|--------|------------------------|
| /taxonomy/subtree | POST | Given an ott id, return complete taxonomy subtree descended from specified taxon | 
| /taxonomy/lica | POST | Given a set of ott ids, get the taxon that is the least inclusive common ancestor (the LICA) of all the identified taxa | 
| /taxonomy/about | POST | Return information about the taxonomy, including version | 
| /taxonomy/taxon | POST | Given an ott id, return information about the specified taxon | 

## Source tree methods
Source trees are associated with studies (publications), and one study can contain multiple trees. OpenTree uses a Git repository of NexSON files as the central datastore, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem). Code for an API for the OpenTree treestore is in [this Github repository](https://github.com/OpenTreeOfLife/phylesystem-api) and there is detailed [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md). We also have a study index in neo4j that provides methods that search across studies. 

| URL                                     | Verb   | Summary                |  
| ----------------------------------------|--------|------------------------|
| `/studies/find_studies`                  | GET    | Return a list of studies that match a given property. If no property provided, returns a list of all studies |
| `/studies/find_trees`                   | GET   | Return a list of trees (and the studies that contain them) that match a given property | 
| `/studies/properties` | GET | Return a list of properties that can be used to search studies and trees | 
| `/study/{STUDY_ID}` | *  | GET retrieves a study, POST creates, PUT updates, DELETE removes |
| `/study/{STUDY_ID}/tree/{TREE_ID}` | GET | Return a single tree from a study |
| `/study/{STUDY_ID}/file/{FILE_ID}` | * | Supporting files: GET retrieves a file, POST creates, PUT updates, DELETE removes |


### Return specific (or all) studies

    GET /studies/find_studies
    
Returns array of study IDs.

*Example:*

    $ curl -L http://api.opentreeoflife.org/phylesystem/v1/study_list  
    
### Return specific trees

    GET /studies/find_trees
    
### Return searchable properties

    GET /studies/properties
    
### Get (create / update / delete) studies

    GET /study/{STUDY_ID}
    
Given a studyID, return a JSON object. The "data" property of that
object will hold the [NexSON](http://purl.org/opentree/nexson) of that study. 
More detailed documentation of the possible arguments and return values are at [phylesystem-api/docs/README.md](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md#fetch-a-study)

*Example:*

    $ curl -L http://api.opentreeoflife.org/phylesystem/v1/study/pg_719

### Get trees from studies

	GET /study/{STUDY_ID}/tree/{TREE_ID}
	
### Get supporting files

	GET /study/{STUDY_ID}/file/{FILE_ID}

## Other API docs
The following links provide information about ongoing development: methods being tested, developed or discussed.  

* [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md)
* [list of neo4j methods](https://github.com/OpenTreeOfLife/opentree/blob/master/neo4j_services_docs.md)
* [Python library for interacting with OpenTree APIs](https://github.com/OpenTreeOfLife/peyotl)
* [Overview of methods used internally between OpenTree components](https://github.com/OpenTreeOfLife/phylesystem-api/wiki/overview-of-open-tree-of-life-api-calls)

If you have questions or feedback, leave an [issue on GitHub](https://github.com/OpenTreeOfLife/feedback/issues) or join us on IRC on the #opentreeoflife channel on [Freenode](http://freenode.net/). 
