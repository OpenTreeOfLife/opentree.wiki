**Warning: this is a draft version undergoing heavy revision on the week of September 8, 2014**

This documentation describes version 2.0 of the Open Tree of Life APIs. There is also documentation for [version 1.0](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs-V1), which is still active but is deprecated and will eventually be retired.  

The Open Tree of Life APIs include services to access the following types of data:

**[Tree of life](#tree_of_life)** : the single draft tree of life that is a combination of the source trees and the opentree reference taxonomy.

**[Graph of life](#graph)** : the neo4j graph database used to build the synthetic tree; contains additional nodes and edges (from taxonomy & source trees) that are not in the synthetic tree.

**[Taxonomic name resolution services](#tnrs)** : methods for resolving taxonomic names to Open Tree of Life Taxonomy identifiers (ott ids).

**[Taxonomy](#taxonomy)** : the opentree taxonomy (OTT), which is a synthesis of different input taxonomies.

**[Studies containing source trees](#studies)** :  extracted primarily from the scientific literature, containing the source trees used to build the draft tree of life.



The base URL for all services:

	http://api.opentreeoflife.org/v2

**Caveats**

* the JSON return values are not consistent between software components. We are working to standardize on the documented [NexSON](http://purl.org/opentree/nexson) format.  
* [neo4j](http://neo4j.org) implements POST for some methods that really should be GET.  

**Questions / Comments**

If you have questions, or have a problem with any of these methods, please leave an issue in the [feedback issue tracker](https://github.com/OpenTreeOfLife/feedback/issues).


## <a name='tree_of_life'></a>Tree of life
Methods to access information about and representations of the (current) draft tree of life. These methods do not accept taxon names as input, but instead require either:
- Open Tree Taxonomy identifiers (ott ids), which can be determined by using the [taxonomic name resolution services](#tnrs), or
- Graph of life node ids, which can be determined using various methods such as [mrca](#mrca).

Detailed descriptions for each method follow below the summary table.

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/tree_of_life/about`](#about_tree) | POST | Return information about the current draft tree itself, including a list of source trees and the taxonomy used to build it. |
|[`/tree_of_life/mrca`](#mrca) | POST | Return the most recent common ancestor of a set of nodes in the draft tree. |
|[`/tree_of_life/subtree`](#subtree_tree) | POST | Return the complete subtree below a given node. |
|[`/tree_of_life/induced_subtree`](#induced_subtree) | POST | Return the induced subtree on the draft tree that relates a set of nodes. |

### <a name="about_tree"></a>about (tree of life)

*Return information about the current draft tree itself, including a list of source trees and the taxonomy used to build it.*

```
POST    /tree_of_life/about
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="mrca"></a>mrca

*Return the most recent common ancestor of a set of nodes in the draft tree.*

```
POST    /tree_of_life/mrca
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="subtree_tree"></a>subtree (tree of life)

*Return the complete subtree below a given node.*

```
POST    /tree_of_life/subtree
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="induced_subtree"></a>induced_subtree

*Return the induced subtree on the draft tree that relates a set of nodes.*

```
POST    /tree_of_life/induced_subtree
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


## <a name='graph'></a>Graph of life
When we construct the tree of life, we load the taxonomy and input trees (a subset of the trees in the study database) into a neo4j graph database. Due to conflict between trees and taxonomy and the fact that the tree of life is binary, the graph contains nodes and edges not in the tree of life. These methods access the full graph database.

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/graph/about`](#about_graph) | POST | Get information about the graph of life itself. |
|[`/graph/source_tree`](#source_tree) | POST | Return a source tree (including metadata) from the graph of life. |
|[`/graph/node_info`](#node_info) | POST | Get information about a node in the graph of life. |

### <a name="about_graph"></a>about

*Get information about the graph of life itself.*

```
POST    /graph/about
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="source_tree"></a>source_tree

*Return a source tree (including metadata) from the graph of life.*

```
POST    /graph/source_tree
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="node_info"></a>node_info

*Get information about a node in the graph of life.*

```
POST    /graph/node_info
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


## <a name='tnrs'></a>Taxonomic name resolution services
Methods for resolving taxonomic names to Open Tree of Life Taxonomy identifiers (ott ids), including finding synonyms / honomyms and performing fuzzy string matching (for matching misspelled names). These methods can use information about taxonomic context to limit search scope and thereby improve performance (e.g. 'search only plants').

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/tnrs/match_names`](#match_names) | POST | Returns a list of potential matches to known taxonomic names. |
|[`/tnrs/autocomplete_name`](#autocomplete_name) | POST | Given a partial (from the beginning) to complete taxonomic name, return a list of potential matches. |
|[`/tnrs/contexts`](#contexts) | POST | Return a list of pre-defined taxonomic contexts (i.e. clades), which can be used to limit the scope of tnrs queries. |
|[`/tnrs/infer_context`](#infer_context) | POST | Return a [taxonomic context](#contexts) given a list of taxonomic names. |

### <a name="match_names"></a>match_names

*Returns a list of potential matches to known taxonomic names.*

```
POST    /tnrs/match_names
```

Accepts one or more taxonomic names and returns information about potential matches for these names to known taxa in OTT. This service uses taxonomic contexts to disambiguate homonyms and misspelled names; a context may be specified using the `context_name` parameter. If no context is specified, then the context will be inferred: the shallowest taxonomic context that contains all unambiguous names in the input set will be used. A name is considered unambiguous if it is not a synonym and has only one exact match to any taxon name in the entire taxonomy.

[Taxonomic contexts](#contexts) are uncontested higher taxa that have been selected to allow limits to be applied to the scope of TNRS searches (e.g. 'match names only within flowering plants'). Once a context has been identified (either user-specified or inferred), all taxon name matches will performed only against taxa within that context.

For a list of available taxonomic contexts, see the [contexts](#contexts) service.

##### Parameters:

**```names``` : strings**<br/>
An array of taxon names to be queried.

```context_name``` : string<br/>
The name of the taxonomic context to be searched

```do_approximate_matching``` : boolean<br/>
A boolean indicating whether or not to perform approximate string (a.k.a. "fuzzy") matching. Will greatly improve speed if this is turned OFF (false). By default, however, it is on (true).

```ids``` : strings<br/>
An array of ids to use for identifying names. These will be assigned to each name in the `names` array. If `ids` is provided, then `ids` and `names` must be identical in length.

```include_deprecated``` : boolean<br/>
A boolean indicating whether or not to include deprecated taxa in the search.

```include_dubious``` : boolean<br/>
Whether to include so-called 'dubious' taxa--those which are not accepted by OTT.

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/tnrs/match_names \
-H 'content-type:application/json' -d \
'{"names":["Aster","Symphyotrichum","Erigeron","Barnadesia"]}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="autocomplete_name"></a>autocomplete_name

*Given a partial (from the beginning) to complete taxonomic name, return a list of potential matches.*

```
POST    /tnrs/autocomplete_name
```

Assumes the input is a taxon name that may be incomplete (i.e. the beginning of a taxon name such as 'Ast', which would match 'Astelia', 'Astilbe', 'Aster', 'Asteroidea', 'Asteraceae', 'Astrantia', etc.). If the input string is an exact string match to an existing taxon name, then only the exact match will be returned, (i.e. the input 'Aster' will produce a single result 'Aster').

If name expansion identifies a valid genus name, the results will not include species names from within that genus, but if a trailing space exists in the input following a valid genus name, then species names will be returned. For example, both 'Garcin' and 'Garcinia' will match the genus name 'Garcinia' itself but will not match any species names within the genus, but 'Garcinia ' (note the trailing space) will match all the species in the genus, and 'Garcinia m' with match all species names in Garcinia with a specific epithet that starts with 'm'.

**IMPORTANT NOTE: This service should not be used for general purpose TNRS queries.** It is optimized for and (obviously) intended for use *only* with autocomplete boxes on web forms. For all name matching purposes other than autocompleting name fields on forms, use the [`match_names`](#match_names) service.

##### Parameters:

**```name``` : string**<br/>
A string containing a single name (or partial name prefix) to be queried against the db

```context_name``` : string<br/>
The name of the [taxonomic context](#contexts) to be searched

```include_dubious``` : boolean<br/>
A boolean indicating whether or not suppressed taxa should be included in the results. Defaults to false (suppressed taxa are not included).

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/autocomplete_name \
-H "content-type:application/json" -d \
'{"name":"Endoxyla","context_name":"All life"}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="contexts"></a>contexts

*Return a list of pre-defined taxonomic contexts (i.e. clades), which can be used to limit the scope of tnrs queries.*

```
POST    /tnrs/contexts
```

Taxonomic contexts are available to limit the scope of TNRS searches. These contexts correspond to uncontested higher taxa such as 'Animals' or 'Land plants'. This service returns a list containing all available taxonomic context names, which may be used as input (via the `context_name` parameter) to limit the search scope of other services including [match_names](#match_names) and [autocomplete_name](#autocomplete_name).

##### Parameters:

*Example command:*

```bash
$ curl -X POST http://api.opentreeoflife.org/v2/tnrs/contexts
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="infer_context"></a>infer_context

*Return a [taxonomic context](#contexts) given a list of taxonomic names.*

```
POST    /tnrs/infer_context
```

Find the least inclusive [taxonomic context](#contexts) that includes all the unambiguous names in the input set. Unambiguous names are names with exact matches to non-homonym taxa. Ambiguous names (those *without* exact matches to non-homonym taxa) are indicated in results.

##### Parameters:

**```names``` : strings**<br/>
An array of taxon names to be queried.

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/tnrs/infer_context \
-H "content-type:application/json" -d \
'{"names":["Pan","Homo","Mus","Bufo","Drosophila"]}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


## <a name='taxonomy'></a>Taxonomy
Methods for accessing information about the current Open Tree of Life taxonomy. These methods require Open Tree of Life Taxonomy identifiers (ott ids), which can be determined using the [tnrs](#tnrs) to match against taxon names.

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/taxonomy/about`](#about_taxonomy) | POST | Return information about the taxonomy, including version. |
|[`/taxonomy/lica`](#lica) | POST | Given a set of ott ids, get the taxon that is the least inclusive common ancestor (the LICA) of all the identified taxa. |
|[`/taxonomy/subtree`](#subtree_taxonomy) | POST | Given an ott id, return complete taxonomy subtree descended from specified taxon. |
|[`/taxonomy/taxon`](#taxon) | POST | Given an ott id, return information about the specified taxon. |

### <a name="about_taxonomy"></a>about (taxonomy)

*Return information about the taxonomy, including version.*

```
POST    /taxonomy/about
```

Return metadata and information about the taxonomy itself. Currently the available metadata is fairly sparse, but includes (at least) the version, and the location from which the complete taxonomy source files can be downloaded.

##### Parameters:

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/taxonomy/about
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="lica"></a>lica

*Given a set of ott ids, get the taxon that is the least inclusive common ancestor (the LICA) of all the identified taxa.*

```
POST    /taxonomy/lica
```

Return information about the least inclusive common ancestral taxon (the LICA) of the identified taxa. A taxonomic LICA is analogous to a most recent common ancestor (MRCA) in a phylogenetic tree. For example, the LICA for the taxa 'Pan' and 'Lemur' in the taxonomy represented by the newick string '(((Pan,Homo,Gorilla)Hominidae,Gibbon)Hominoidea,Lemur)Primates' is 'Primates'.

##### Parameters:

**```ott_ids``` : longs**<br/>
The ott ids (in an array) for the taxa whose LICA is to be found.

```include_lineage``` : boolean<br/>
Whether or not to include information about the higher level taxa that include the identified LICA. By default, this option is set to false. If it is set to true, the lineage will be provided in an ordered array, with the least inclusive taxa at lower indices (i.e. higher indices are higher taxa).

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/taxonomy/lica \
-H 'content-type:application/json' -d \
'{"ott_ids":[515698,590452,409712,643717]}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="subtree_taxonomy"></a>subtree (taxonomy)

*Given an ott id, return complete taxonomy subtree descended from specified taxon.*

```
POST    /taxonomy/subtree
```

Extract and return the inclusive taxonomic subtree i.e. (a subset of the taxonomy) below a given taxon. The taxonomy subtree is returned in newick format.

##### Parameters:

**```ott_id``` : long**<br/>
The OTT id of the taxon of interest.

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/taxonomy/subtree \
-H 'Content-type:application/json' -d '{"ott_id":515698}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="taxon"></a>taxon

*Given an ott id, return information about the specified taxon.*

```
POST    /taxonomy/taxon
```

Get information about a known taxon in the taxonomy.

##### Parameters:

**```ott_id``` : long**<br/>
The OTT id of the taxon of interest.

```include_lineage``` : boolean<br/>
Whether or not to include information about all the higher level taxa that include this one. By default, this option is set to false. If it is set to true, the lineage will be provided in an ordered array, with the least inclusive taxa at lower indices (i.e. higher indices are higher taxa).

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/taxonomy/taxon \
-H 'content-type:application/json' -d '{"ott_id":515698}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


## <a name='studies'></a>Studies containing source trees
Source trees are associated with studies (publications), and one study can contain multiple trees. OpenTree uses a Git repository of NexSON files as the central datastore, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem). Code for an API for the OpenTree treestore is in [this Github repository](https://github.com/OpenTreeOfLife/phylesystem-api) and there is detailed [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md). We also have a study index in neo4j that provides methods that search across studies.

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/studies/find_studies`](#find_studies) | POST | Return a list of studies that match a given property. If no property provided, returns a list of all studies. |
|[`/studies/find_trees`](#find_trees) | POST | Return a list of trees (and the studies that contain them) that match a given property. |
|[`/studies/properties`](#properties) | POST | Return a list of properties that can be used to search studies and trees. |
|[`/study/{STUDY_ID}`](#study) | GET | Return a study. |
|[`/study/{STUDY_ID}/tree/{TREE_ID}`](#tree) | GET | Return a tree from within a study. |
|[`/study/{STUDY_ID}/file/{FILE_ID}`](#supporting_file) | GET | Return a supporting file attached to a study. |

### <a name="find_studies"></a>find_studies

*Return a list of studies that match a given property. If no property provided, returns a list of all studies.*

```
POST    /studies/find_studies
```

Perform a simple search for indexed studies. To find all studies, omit both the property and the value from your query.

##### Parameters:

```exact``` : boolean<br/>
Whether to perform exact matching ONLY. Defaults to false, i.e. fuzzy matching is enabled. Fuzzy matching is only available for some string properties.

```property``` : string<br/>
The property to be searched on. A list of searchable properties is available from the [properties](#properties) service. To find all studies, omit both the property and the value from your query.

```value``` : string<br/>
The value to be searched. This must be passed as a string, but will be converted to the datatype corresponding to the specified searchable value. To find all studies, omit both the property and the value from your query.

```verbose``` : boolean<br/>
Whether or not to include all metadata. By default, only the nexson ids of elements will be returned.

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/studies/find_studies \
-H 'Content-type: application/json' -d \
'{"property":"ot:studyId","value":"pg_719","verbose":true}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="find_trees"></a>find_trees

*Return a list of trees (and the studies that contain them) that match a given property.*

```
POST    /studies/find_trees
```

Perform a simple search for trees in indexed studies.

##### Parameters:

**```property``` : string**<br/>
The property to be searched on. A list of searchable properties is available from the [properties](#properties) service.

**```value``` : string**<br/>
The value to be searched. This must be passed as a string, but will be converted to the datatype corresponding to the specified searchable value.

```exact``` : boolean<br/>
Whether to perform exact matching ONLY. Defaults to false, i.e. fuzzy matching is enabled. Fuzzy matching is only available for some string properties.

```verbose``` : boolean<br/>
Whether or not to include all metadata. By default, only the nexson ids of elements will be returned.

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/studies/find_trees \
-H 'Content-type: application/json' -d \
'{"property":"ot:ottTaxonName","value":"Garcinia"}'
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="properties"></a>properties

*Return a list of properties that can be used to search studies and trees.*

```
POST    /studies/properties
```

Get a list of properties that can be used to search for studies and trees.

##### Parameters:

*Example command:*

```bash
$ curl -X POST http://devapi.opentreeoflife.org/v2/studies/properties
```

*Example result:*    
```json
<html><body><h1>invalid request</h1></body></html>
```


### <a name="study"></a>study

*Return a study.*

```
GET    /study/{STUDY_ID}
```

Given a studyID, return a JSON object. The 'data' property of that
object will hold the [NexSON](http://purl.org/opentree/nexson) of that study. 
More detailed documentation of the possible arguments and return values are at [phylesystem-api/docs/README.md](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md#fetch-a-study)

##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="tree"></a>tree

*Return a tree from within a study.*

```
GET    /study/{STUDY_ID}/tree/{TREE_ID}
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


### <a name="supporting_file"></a>supporting file

*Return a supporting file attached to a study.*

```
GET    /study/{STUDY_ID}/file/{FILE_ID}
```



##### Parameters:

*Example command:*

```bash
$ 
```

*Example result:*    
```json

```


## Other API docs
The following links provide information about ongoing development: methods being tested, developed or discussed.  

* [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md)
* [list of neo4j methods](https://github.com/OpenTreeOfLife/opentree/blob/master/neo4j_services_docs.md)
* [Python library for interacting with OpenTree APIs](https://github.com/OpenTreeOfLife/peyotl)
* [Overview of methods used internally between OpenTree components](https://github.com/OpenTreeOfLife/phylesystem-api/wiki/overview-of-open-tree-of-life-api-calls)

If you have questions or feedback, leave an [issue on GitHub](https://github.com/OpenTreeOfLife/feedback/issues) or join us on IRC on the #opentreeoflife channel on [Freenode](http://freenode.net/).
