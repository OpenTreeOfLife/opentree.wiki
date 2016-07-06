The [Open Tree of Life curator application](https://tree.opentreeoflife.org/curator) allows users to add new trees and edit existing trees in the OpenTree database. You will need a [GitHub account](https://github.com/join) to start. See [[OpenTree user accounts and GitHub]] for more information about setting up your account and why we use GitHub. 

* [Minimal curation requirements for synthesis](#minimal-curation-requirements-for-synthesis)
* [Adding a new study](#adding-a-new-study)
* [Adding a tree to a study](#adding-trees-to-studies)
* [OTU mapping](#otu-mapping)
* [Tree metadata](#tree-metadata)
* [Nominate for synthesis](#nominate-tree-for-inclusion-in-the-synthetic-tree)


Here is a step by step guide to adding a study to the Open Tree of life database. If you are interested in gory detail about the GitHub datastore, see this [Phylesystem publication](http://dx.doi.org/10.1093/bioinformatics/btv276).

<h2>Minimal curation requirements for synthesis</h2>
For a tree to be included in the synthetic tree:
* the tree must published (i.e. associated with a published manuscript)
* tip labels in the tree must be mapped to taxonomic names in the Open Tree Taxonomy 
* the tree needs to be rooted (and a curator must confirm the location of the root)
* the ingroup clade that was the focus of the study must be identified
* if there is more than one tree in a study, one tree must be marked as "preferred"
* tree must be nominated for synthesis


<h2 id="add_study">Adding a new study</h2>
Trees in Open Tree of Life are associated with published studies (one or more trees per study). You do not need to be an author of a publication to add the study and import trees.   

- Go to https://tree.opentreeoflife.org/curator

- Search for the publication DOI, to see if your study has already been uploaded.  
    If it has, check to see that the tip labels are correctly mapped, and the tree's rooting is appropriate.  
    This is an open curation project - even if someone else uploaded the tree, please login and edit it if the information is not complete or correct!  

If your tree isn't already posted:  
- Login. Use your github account if you have one, or create one.    

To add a new study, on the main [curator page](https://tree.opentreeoflife.org/curator), click the ``Add new study`` button:

![Add new study](images/add_new_study.png)

You have the option of importing trees from [TreeBASE](http://treebase.org) or uploading from your computer. When importing, you need to say something about the licensing for this data. Unless the data has a pre-existing license from another source, we recommend the [CC0 copyright waiver](https://creativecommons.org/choose/zero/), which facilitates re-use and eventual deposition in [Dryad](https://datadryad.org) for archival. Trees from TreeBASE have no existing license. Tree from Dryad have a CC0 waiver. 

![Import options](images/import_options.png)

<h2 id="add_tree">Adding trees to studies</h2>
The Trees tab has all info about trees for a study. If you imported from TreeBASE, all of the trees associated with the study should already be imported. You can add additional trees, but there will be a warning message (ideally, additional trees should added to TreeBASE and then imported to OpenTree). 

If this is a non-TreeBASE study, you can paste in a tree or upload a file. On the right side of the window (you may want to hide the help text):

<img src="images/add_tree.png" alt="Add tree" width="240"/>

Formats accepted: Newick, NEXUS, NeXML.  

Note: while multiple tree estimates such as from different inference methods can be useful, we are not collecting replicate trees, e.g. bootstrap resamples.  

If you upload multiple trees, please select one as "preferred" i.e. the tree that you think best captures the conclusions of the study and relationships in the group.  
    
![Treepref](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/482a1ae27f5a54ef4b1919563aaf9bbeaa8d7ff8/treepref.png)

<h2 id="otu_mapping">OTU mapping</h2>
Combining trees (with other trees, or other data) requires that we map the tip labels to a common set of taxonomic names. During synthesis, we prune off any taxa not mapped to the Open Tree Taxonomy, OTT. OTT contains name from GenBank, Index Fungorum, GBIF and SILVA. 

- Use the OTU mapping tab to map tip labels to standardized identifiers  

Select the taxonomic names that you want to map, and click "Map selected OTUs" on the right side. The mapping options along the right side (shown below) can simplify mapping from lab codes to taxon names  

![Mapping](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/mappinghelp.png)

* If you have a large number of OTUs, or homonyms, you can improve the accuracy and efficiency by limiting the mapping to names in a specified higher taxa.
* if the names contain lab codes, accession numbers, etc, you can modify the name before mapping, either manually or by using regular expressions to pattern match. 
* You can also type in alternate spellings or synonyms to assist in mapping
  
![OTU](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/mappsyn.png)

In some cases, especially when names have changed or there are spelling errors, it is necessary to check the GenBank record as reported in the publication in order to identify the correct name for tips.

If your tree contains a tip label that you think should map but does not, you can [add this taxon to the taxonomy](Adding-tips-from-trees-to-the-taxonomy). 

<h2 id="tree_metadata">Tree metadata</h2>
The most important bits here are to make sure that the trees are rooted correctly and that the ingroup is specified (relationships in the outgroup can be strange, so we prune those off for synthesis). You can also add general metadata about the tree, which helps with tree ranking and general reuse. On the Trees tab, select a tree from the list to open the tree editing list. 


You can add metadata about the tree:

![Tree metadata](images/tree_properties.png)

And specify the ingroup node or root node (you can also select an edge and re-root on that edge):

![Roots and ingroups](images/root_ingroup.png)


<h2 id="add_tree">Nominate tree for inclusion in the synthetic tree</h2>

For a tree to contribute to synthesis, it needs to be explicitly nominated. You do this by adding the tree to one of our synthesis collections - see the [collections](Working-with-tree-collections) documentation for details. As of spring 2016, we are starting to go through the database and automatically add trees with the minimum requirements, but if you want to propose a specific tree for synthesis, it is definitely faster to add it to a collection.


On the `Trees` tab, click on any tree to open the tree browser. Then, select the `Collections` tab.

![Nominate](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/847ad501630816c517795343a7c6d0c392715987/Nominate.png)

Click on "Add tree to an existing collection"
The [Inputs to synthesis](https://tree.opentreeoflife.org/curator/collections/?match=opentreeoflife) collections are the lists of trees currently used to create the [synthetic tree](https://tree.opentreeoflife.org). If you want to include a tree in synthesis, add it to the appropriate collection or to "Inputs to synthesis (default)".
You can also rank the tree in the list, which will make it override conflicts from lower-ranked trees. Note that all trees in the default synthesis collection are always going to be lower-ranked than any of the taxon-based collections.  



<h2 id="Saving">Save your work</h2> 
Add a short comment about what you have done
![Save](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/86da56675160452abb1813dc975c1e10014f42d5/savedia.png)

This save will create a commit in the Phylesystem git repository, mirrored on github at https://github.com/OpenTreeOfLife/phylesystem-1. This means that all changes are traceable, and revertable.

Your tree is now readily sharable with standardized taxon names, and can contribute to future versions of the synthetic Open Tree of Life if it meets the requirements for synthesis.  

##Thank you for contributing!