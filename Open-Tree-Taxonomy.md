This page describes the new (as of April 2013) 2.0 version of the taxonomy used by the Open Tree of Life project.

There were some objections to the previous name "OTToL," and I was among the objectors, so I'm trying out the new name "OTT" (Open Tree taxonomy).

The taxonomy is a merge of NCBI Taxonomy and a version of the GBIF taxonomy generated in July 2012.

New features / changes since version 1 (which I'll call OTToL 1.0 or OTT 1.0) from March 2013:
* Use of synonyms from NCBI in resolving taxa from GBIF
* A more careful merging method, some errors fixed
* Update to more recent version of NCBI (previous was from approximately March 1)
* Inclusion of "unclassified" taxa from NCBI
* About 600,000 additional taxa from GBIF
* A full mapping from "preottol" is provided

OTT 2.0 is provided as a suite of files, currently located at http://opentree.mumble.net/ott2.0/
* taxonomy - the taxonomy itself
* synonyms - to be done
* deprecated - taxa that need to be deleted because they were deemed incorrect in some regard
* aux - mapping of PreOTToL ids into OTT
* log - detailed trace of merge algorithm for cases in which the process was "interesting"

### Taxonomy file
There is one row per taxon.  The column separator (following NCBI's example) is tab-stroke-tab.

Columns:
1. OTT identifier - these have been kept stable relative to OTToL 1.0
1. OTT identifier for the parent of this taxon, or empty if none
1. Name (e.g. "Rana palustris")
1. Rank ("genus" etc.)
1. Sources - this takes the form  tag:id,tag:id  where tag is a short string identifying the source taxonomy (currently just "ncbi" or "gbif") and id is the numeric accession number within that taxonomy
1. Unique name - if the name is a homonym, then the name qualified with its rank and the name of its parent taxon, e.g. "Roperia (genus in family Hemidiscaceae)"

### Synonyms file
TBD

### Deprecated
Column separator is tab.
Of primary interest is the first column, which is an OTT identifier for a taxon in a previous version of OTT/OTToL, that in this version has been deprecated.  Any uses of such an id ought to be reprocessed by a TNRS or similar mechanism.

### Aux (Pre-OTToL mapping)
Column separator is tab.
1. Pre-OTToL identifier
1. OTT identifier, or empty if there was a mapping of the Pre-OTToL id to OTToL 1.0 but no mapping in OTT 2.0.
1. Comment, for JAR's use

### Log file
Currently this is probably only readable by me (JAR).  Can be used for diagnosing problems and explaining decisions.
Column separator is tab.

### Usual disclaimers
* This is not authoritative
* Mistakes might come from any of the sources (NCBI Taxonomy, GBIF) or introduced by us 

### Future work
* Incorporate additions from source trees proposed via treemachine and/or phylografter, as needed
* Update to newer version of GBIF
* Propagate provenance provided by GBIF
* Add other taxonomies?
* Manual corrections?
* GBIF synonyms ??