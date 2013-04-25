This page describes the new (as of April 2013) 2.0 version of the taxonomy used by the Open Tree of Life project.

There were some objections to the previous name "OTToL," and I was among the objectors, so I'm trying out the new name "OTT" (Open Tree taxonomy).

The taxonomy is a merge of NCBI Taxonomy and a version of the GBIF taxonomy generated in July 2012.

The taxonomy is provided as a suite of files, currently located at http://opentree.mumble.net/ott2.0/
* deprecated - taxa that need to be deleted because they were deemed incorrect in some regard
* aux - mapping of PreOTToL ids into OTT
* taxonomy - the taxonomy itself
* log - detailed trace of merge algorithm for names for which the process was "interesting".  Currently this is probably only readable by me (JAR).  Can be used for diagnosing problems


New features / changes:
* Use of synonyms from NCBI in resolving taxa from GBIF
* A more careful merging method, some errors fixed
* Update to more recent version of NCBI (previous was from approximately March 1)
* Inclusion of "unclassified" taxa from NCBI
* About 600,000 additional taxa from GBIF

Usual disclaimers
* This is not authoritative
* Mistakes might come from any of the sources (NCBI Taxonomy, GBIF) or introduced by us 