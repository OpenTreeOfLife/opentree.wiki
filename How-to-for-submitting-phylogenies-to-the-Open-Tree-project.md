The [Open Tree of Life curator application](https://tree.opentreeoflife.org/curator) allows users to add and edit trees in the OpenTree database. You will need a [GitHub account](https://github.com/join) to start. 

* [Minimal curation requirements for synthesis](#minimal-curation-requirements-for-synthesis)
* [Adding a new study](#adding-a-new-study)
* [Adding a tree to a study](#adding-trees-to-studies)
* [Tree metadata](#tree-metadata)
* [OTU mapping](#otu-mapping)


Here is a step by step guide to adding a study to the Open Tree of life database

<h2>Minimal curation requirements for synthesis</h2>
For a tree to be included in the synthetic tree:
* the tree needs to be rooted (and the location of the root confirmed by a curator)
* the ingroup clade that was the focus of the study much be identified
* the tree must be marked as "preferred"
* tip labels in the tree must be mapped to taxonomic names in the Open Tree Taxonomy 


- Go to https://tree.opentreeoflife.org/curator

- Search for the publication DOI, to see if your study has already been uploaded.  
    If it has, check to see that the tip labels are correctly mapped, and the tree's rooting is appropriate.  
    This is an open curation project - even if someone else uploaded the tree, please login and edit it if the information is not complete or correct!  

If your tree isn't already posted:  
- Login. Use your github account if you have one, or create one.    

<h2 id="add_study">Adding a new study</h2>
Trees in Open Tree of Life are associated with published studies (one or more trees per study). To add a new study, on the main [curator page](https://tree.opentreeoflife.org/curator), click the ``Add new study`` button:

![Add new study](images/add_new_study.png)

You have the option of importing trees from [TreeBASE](http://treebase.org) or uploading from your computer. When importing, you need to say something about the licensing for this data. Unless the data has a pre-existing license from another source, we recommend the [CC0 copyright waiver](https://creativecommons.org/choose/zero/), which facilitates re-use and eventual deposition in [Dryad](https://datadryad.org) for archival.  

![Import options](images/import_options.png)

<h2 id="add_tree">Adding trees to studies</h2>
The Trees tab has all info about trees for a study. If you imported from TreeBASE, all of the tree associated with the study should already be imported. You can add additional trees, but there will be a warning message. 

If this is a non-TreeBASE study, you can paste in a tree or upload a file. On the right side of the window (you may want to hide the help text):

<img src="images/add_tree.png" alt="Add tree" width="240"/>



- Add the publication DOI to ensure that the tree is correctly linked to its publication information, and there are no duplicates.  

- Click on the "Trees" tab.  

- Use the box in the lower right corner to upload a tree or trees.  

![AddTree](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/addtree.png)
 
    Formats accepted: newick, NEXUS, NeXML or direct import from TreeBASE
    Tree must be published and associated with a reference and DOI.
    It doesn't have to be a tree you created, but for it to be included in synthesis it must meet the minimum curation requirements described above.

Note: while multiple tree estimates such as from different inference methods can be useful, we are not collecting replicate trees, e.g. bootstrap resamples  


If you upload multiple trees, please select one as "preferred" i.e. the tree that you think best captures relationships in that group.  
    
![Treepref](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/482a1ae27f5a54ef4b1919563aaf9bbeaa8d7ff8/treepref.png)


<h2 id="tree_metadata">Tree metadata</h2>
The most important bits here are to make sure that the trees are rooted correctly and that the ingroup is specific (relationships in the outgroup can be strange, so we prune those off for synthesis). You can also add general metadata about the tree, which helps with tree ranking and general reuse. On the Trees tab, select a tree from the list to open the tree editing list. 

You can add metadata about the tree:

![Tree metadata](images/tree_properties.png)

And specify the ingroup node or root node (you can also select an edge and re-root on that edge):

![Roots and ingroups](images/root_ingroup.png)


<h2 id="otu_mapping">OTU mapping</h2>
Combining trees (with other trees, or other data) requires that we map the tip labels to a common set of taxonomic names. We prune off any taxa not mapped to the Open Tree Taxonomy. 

- Use the OTU mapping tab to map tip labels to standardized identifiers  

Select the taxonomic names that you want to map, and click "Map selected OTUs" on the right side.  
    Note: the mapping options along the right side can simplify mapping from lab codes to taxon names  

![Mapping](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/mappinghelp.png)

* If you have a large number of OTUs, or homonyms, you can improve the accuracy and efficiency by limiting the mapping to names in a specified higher taxa.
* if the names contain lab codes, accession numbers, etc, you can modify the name before mapping, either manually or by using regular expressions to pattern match. 
* You can also type in alternate spellings or synonyms to assist in mapping
  
![OTU](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/mappsyn.png)

In some cases, especially when names have changed or there are spelling errors, it is necessary to check the GenBank record as reported in the publication in order to identify the correct name for tips.

<h2 id="Saving">Save your work</h2> 
Add a short comment about what you have done
![Save](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/86da56675160452abb1813dc975c1e10014f42d5/savedia.png)

This save will create a commit in the Phylesystem git repository, mirrored on github at https://github.com/OpenTreeOfLife/phylesystem-1. This means that all changes are traceable, and revertable.

Your tree is now readily sharable with standardized taxon names, and can contribute to future versions of the synthetic Open Tree of Life if it meets the requirements for synthesis.  

##Thank you for contributing!