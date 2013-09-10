List of features required for data curation interface, divided into those already present in phylografter and those that are new. 

### Features already present in Phylografter
1. Curating studies:
    1. Citation information: Users can enter citation information or enter a DOI and have citation information parsed from the DOI
    1. Import study from treebase: Users can import directly from TreeBASE by entering a TreeBASE ID or by uploading a NeXML file.
    1. Define ingroup/ focal clade visually: this is the clade of interest for the study. This may include the entire ingroup (default?), or only a portion of the ingroup. 
    1. interface for mapping tree labels to names in OTT
    1. Allow users to create an account / login in order to add or modify study data. 
    1. labels: Allow curators to tag studies with free text labels
1. Viewing / searching studies
    1. List all studies
    1. View data for any study, including visualization of uploaded trees
    1. Search studies by various metadata: this currently includes citation information, curator, year, date uploaded, focal clade, list of any / all OTUs 

### New features not present in Phylografter
1. Ability to delete a tree
1. Validation of uploaded files: user can upload a file and check for compatibility with opentree data sharing requirements. Should accept nexml, nexus, phyml at minimum. 
1. Re-root trees in visual editor
1. Read and write changes to nexson file store: the curation tool needs to write to the main document store and also read in from document store. 
1. TNRS: some taxa mapping is currently being done in treemachine, and it should all be happening in the curation interface
1. Single sign-on: users should be able to use a single login with all opentree tools; also allows us to show activity across tools
1. Status list: show the list studies w.r.t. incorporation in synthetic tree. See [mockup1](https://nescent.mybalsamiq.com/projects/opentreeoflife/Study%20status) and [mockup2](https://nescent.mybalsamiq.com/projects/opentreeoflife/Study%20status%202).
