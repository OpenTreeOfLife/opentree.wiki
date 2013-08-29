The purpose of the patch facility is to permit custom additions and repairs
to the [[Open Tree Taxonomy]] (OTT).

This is not a very tasteful or flexible notation; that it why this is the _interim_ patch feature, not the patch feature.  We hope that this mechanism will be replaced with something better in the future.

In the process of constructing a new version of the taxonomy (OTT), patches are applied after
the source taxonomies (NCBI, GBIF, ...) are algorithmically combined,
but before OTT identifiers are assigned (or reassigned) to taxa.
Patches can therefore refer to parts of any of the input taxonomies,
or to details of the way in which they were combined.

Patches reside in a series of patch files, which are kept in the
'opentree' git repository (see
<https://github.com/OpenTreeOfLife/opentree/tree/master/smasher/edits> ).
The order in which the patch files are processed is not defined, but
within each patch file the patches are processed in order from top to
bottom.

Each patch file is a plain (UTF-8) text file containing a tab-delimited table.  Blank rows and rows beginning with '#' are ignored.

Please make liberal use of comment lines '#' to explain the reason for the change.

The columns of a patch file are as follows

* command - what kind of operation to perform (see below)
* name1  - the name of a taxon (call it taxon1)
* rank	 - rank to be associated with taxon1
* name2	 - the name of another taxon (call it taxon2)
* context - the name of a taxon that is an ancestor of taxon1 and taxon2 (for homonym disambiguation)
* sourceInfo - abbreviated information about the source of this taxon, see below

If neither name1 nor name2 is a homonym (of some other name) then context can be 'life'. Otherwise context should be some non-homonym name with the property that the taxon it names has at most one descendant named name1 (or name2).

The commands are:

### add - taxon1 is a (probably new) child of taxon2

* taxon2 should already exist in the taxonomy.
* If taxon1 already exists, no action is taken.  The command is flagged as an error if taxon1's parent is other than taxon2, or if its rank is not as given.
* Otherwise taxon1 is added to the taxonomy as a child of taxon2, with the specified rank.

### synonym - name1 is a name for taxon2

* taxon2 should already exist in the taxonomy.
* If name1 is already a name for taxon2, no action is taken.
* Otherwise name1 is added as a name for taxon2 (i.e. a synonym of name2).
* The rank field should be blank.

### move - change taxon1's parent

* taxon1 and taxon2 should already exist.
* taxon2 is made to be the parent of taxon1.
* The rank of taxon1 is made to be as specified.

### prune - delete a taxon and its descendants

* taxon1 should exist; if it doesn't no action is taken.
* name2 should be blank.

### elide - delete a taxon but not its descendants

Its children are altered so that their parent becomes the parent of the deleted taxon.

* taxon1 should exist; if it doesn't no action is taken.
* name2 should be blank.

## The sourceInfo field

This is used to provide source or provenance information for newly added taxa.  When a taxon is being added, **under no circumstances should this field be left empty.**
* This should be a reference to an accession in an established taxonomic database.
* If no such reference is available, it should be a reference to a published description of the taxon in question.
* If no such reference is available, it should be the DOI for the article reporting the study, assuming it explains the new name (and it should!).
* If there is no DOI for the article, use the best (most stable) possible URL for the article you can get ahold of.

Examples
* ncbi:1234  - the taxon comes from record 1234 of the NCBI taxonomy
* gbif:1234  - the taxon comes from record 1234 of the GBIF taxonomy
* IF:1234  - Index Fungorum
* MB:1234  - Mycobank
* http://dx.doi.org/10.12345  - see published article
* http:...  - any other URL

Other source prefixes can be added on request.  Submit the request as an issue in 
the 'opentree' issue tracker
<https://github.com/OpenTreeOfLife/opentree/issues>.
Absent any other kind of provenance, simply provide a URL that goes to an 
explanation of the name.