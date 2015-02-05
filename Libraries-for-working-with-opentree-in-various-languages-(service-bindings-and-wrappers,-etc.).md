
Bindings
========

At the 2014 hackathon a set of bindings on the API were developed.  All the API URLs (excepting the tnrs autocomplete) were assigned names. These method names are used in the [shared testing framework][0].  The methods were added to three frameworks in [R][2], [Python][1], and [Ruby][3].  Calling these methods in those frameworks returns the API response in it's native json format, i.e. no additional manipulation is done on the response.

* tol_about
* tol_mrca
* tol_subtree
* tol_induced_tree
* gol_about
* gol_source_tree
* gol_node_info
* tnrs_match_names
* tnrs_contexts
* tnrs_infer_context
* taxonomy_about
* taxonomy_lica
* taxonomy_subtree
* taxonomy_taxon
* studies_find_studies
* studies_find_trees
* studies_properties
* get_study
* get_study_tree

[0]: https://github.com/OpenTreeOfLife/shared-api-tests
[1]: https://github.com/OpenTreeOfLife/pyopentree
[2]: https://github.com/fmichonneau/rotl
[3]: https://github.com/SpeciesFileGroup/bark 

