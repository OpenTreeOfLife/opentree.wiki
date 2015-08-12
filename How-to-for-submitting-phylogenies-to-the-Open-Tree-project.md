- Locate a tree file  
    Formats accepted: newick, NEXUS, NeXML or direct import from TreeBASE
    Tree must be published and associated with a refence and DOI.
    It doesn't have to be a tree you created

- Go to https://tree.opentreeoflife.org/curator

- Search for the publication DOI, to see if your tree has already been uploaded.  
    If it has, check to see that the tip labels are correctly mapped, and the rooting is appropriate.  
    This is an open curation project - even if someone else uploaded the tree, please login and edit it if the information is not complete or correct!  

If your tree isn't already posted:  
- Login. Use your github account if you have one, or create one.    

- Click "Add new study".  

- Adding the publication DOI to ensure that the tree is correctly linked to its publication information, and there are not duplicates.  

- Click on the "Trees" tab.  

- Use the box in the lower right corner to upload a tree or trees.  

![AddTree](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/addtree.png)
 

Note: while multiple tree estimates such as from different inference methods can be useful, we are not collecting replicate trees, e.g. bootstrap resamples  


If you upload multiple trees, please seleted one as "preferred" i.e. the tree that you think best captures relationships in that group.  
    
![Treepref](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/482a1ae27f5a54ef4b1919563aaf9bbeaa8d7ff8/treepref.png)


- Click on the tree name to view the tree, determine if it is correctly rooted, and re-root if necessary  

- Use the OTU mapping tab to map tip labels to standardized identifiers  
    Click the "Map selected OTU's" button to attempt to automatically map names to opentree identifiers.  

    Note: the mapping options along the right side can simplify mapping from lab codes to taxon names  

![Mapping](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/mappinghelp.png)


  You can also type in alternate spellings or synonyms to assist in mapping
  
![OTU](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/a3dfa9a587d103ca63945d155c8f8d48f44255d0/mappsyn.png)

In some cases, especially when names have changed or there are spelling errors, it is necessary to check the GenBank record as reported in the publication in order to identify the correct name for tips.

- Check the metadata for this study in the metadata tab.  

- Save your work! 
 
Add a short comment about what you have done
![Save](https://gist.github.com/snacktavish/5d62684a4689607738e5/raw/86da56675160452abb1813dc975c1e10014f42d5/savedia.png)

Your tree is now readily sharable with standardized taxon names, and can contribute to future versions of the synthetic Open Tree of Life.  

- requirements for inclusion in synthesis:
    * trees must be published  
    * trees must be rooted  
    * the position of the root must be confirmed by a curator (because the root in the tree file might not match the root in the publication)  
    * tip labels need to be mapped to taxa in the Open Tree Taxonomy. Any tip labels not mapped will be pruned before import into the synthesis pipeline  
    * if a publication (study) contains more than one phylogeny, one of the tree must be marked as ‘preferred’  

##Thank you for contributing!