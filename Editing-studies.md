The [Open Tree of Life curator application](https://tree.opentreeoflife.org/curator) allows users to add and edit trees in the OpenTree database. You will need a [GitHub account](https://github.com/join) to start. 

* [Minimal curation requirements for synthesis](#minimal-curation-requirements-for-synthesis)
* [Adding a new study](#adding-a-new-study)
* [Adding a tree to a study](#adding-trees-to-studies)
* [Tree metadata](#tree-metadata)
* [OTU mapping](#otu-mapping)

<h2>Minimal curation requirements for synthesis</h2>
For a tree to be included in the synthetic tree:
* the tree needs to be rooted (and the location of the root confirmed by a curator)
* the ingroup clade that was the focus of the study much be identified
* the tree must be marked as "preferred"
* tip labels in the tree must be mapped to taxonomic names in the Open Tree Taxonomy 

<h2 id="add_study">Adding a new study</h2>
Trees in Open Tree of Life are associated with published studies (one or more trees per study). To add a new study, on the main [curator page](https://tree.opentreeoflife.org/curator), click the ``Add new study`` button:

![Add new study](images/add_new_study.png)

You have the option of importing trees from [TreeBASE](http://treebase.org) or uploading from your computer. When importing, you need to say something about the licensing for this data. Unless the data has a pre-existing license from another source, we recommend the [CC0 copyright waiver](https://creativecommons.org/choose/zero/), which facilitates re-use and eventual deposition in [Dryad](https://datadryad.org) for archival.  

![Import options](images/import_options.png)

<h2 id="add_tree">Adding trees to studies</h2>
The Trees tab has all info about trees for a study. If you imported from TreeBASE, all of the tree associated with the study should already be imported. You can add additional trees, but there will be a warning message. 

If this is a non-TreeBASE study, you can paste in a tree or upload a file. On the right side of the window (you may want to hide the help text):

![Add tree](images/add_tree.png)
<img src="images/add_tree.png" alt="Add tree" style="width: 100px;"/>

<h2 id="tree_metadata">Tree metadata</h2>
The most important bits here are to make sure that the trees are rooted correctly and that the ingroup is specific (relationships in the outgroup can be strange, so we prune those off for synthesis). You can also add general metadata about the tree, which helps with tree ranking and general reuse. On the Trees tab, select a tree from the list to open the tree editing list. 

You can add metadata about the tree:

![Tree metadata](images/tree_properties.png)

Add specify the ingroup node or root node (you can also select an edge and re-root on that edge):

![Roots and ingroups](images/root_ingroup.png)

<h2 id="otu_mapping">OTU mapping</h2>
Combining trees (with other trees, or other data) requires that we map the tip labels to a common set of taxonomic names. We prune off any taxa not mapped to the Open Tree Taxonomy. 

Select the taxonomic names that you want to map, and click "Map selected OTUs" on the right side.  

* If you have a large number of OTUs, or homonyms, you can improve the accuracy and efficiency by limiting the mapping to names in a specified higher taxa.
* if the names contain lab codes, accession numbers, etc, you can modify the name before mapping, either manually or by using regular expressions to pattern match. 

![OTU mapping](images/otu_mapping.png)


