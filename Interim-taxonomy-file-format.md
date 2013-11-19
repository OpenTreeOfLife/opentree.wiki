I didn't invent this format, I inherited it from Stephen, who copied it from NCBI...

A better format to use would be Darwin Core Archive, which is used by GBIF.  TBD.

***

Following is the very limited format for taxonomy source files.  Each
source taxonomy (NCBI, GBIF, ...) has its own script that converts its
native format into this format.

There should be one directory per taxonomy; the directory should be named descriptively.  The contents of the directory are files with fixed names.  Example: mycobank/taxonomy.tsv, mycobank/synonyms.tsv.

## Character encoding

All files should use the UTF-8 character encoding.  Native taxonomy files often use some other encoding, so conversion might be necessary.  Some aggregated taxonomies on the web have gotten this wrong and are a mess of mixed encodings and spurious re-encodings.

## Taxonomy

File taxonomy.tsv:

Four columns, each column followed by tab - vertical bar - tab.

There should be a header row, which looks like:

uid	|	parent_uid	|	name	|	rank	|	

Followed by one row per taxon.

Column 1: identifier - an integer identifier for the taxon, unique within this file.  Should be native accession number whenever possible, sine

Column 2: parent taxon identifier, or the empty string if there is no parent.

Column 3: name - arbitrary text for the taxon name; not necessarily unique within the file.

Column 4: rank, e.g. species, family, class.  Should be all lower case.  If no rank is assigned, or the rank is unknown, put "no rank".

Example (from NCBI):

5157	|	1028423	|	Ceratocystis	|	genus	|	
5156	|	91171	|	Gondwanamyces proteae	|	species	|	

## Synonyms

Usually there are synonyms.  These go into a second file, synonyms.tsv.  This file should have a header row (although currently the code doesn't handle a header row; I will fix this).  Thereafter there are four columns:

Column 1: identifier - the id for the taxon (from the other file) that
this synonym resolves to

Column 2: synonym - the synonymic taxon name

Column 3: type - typically will be 'synonym' but could be any of the
NCBI synonym types (authority, common name, etc.)

Column 4: I don't know what this is for.  Seems to always be empty,
and is ignored by taxonomy synthesis.

Example from NCBI:

89373	|	Flexibacteraceae	|	synonym	|	|	


## Issues

Each taxonomy has overall metadata.  This should be placed in a file as well, but currently is not.  I don't know what format to use (TSV, JSON, etc.).

Some taxonomies use accession ids that are not integers.  This is a
problem because the code currently assumes the ids are integers.  This
is not an essential assumption, just a performance hack.  It can be
changed but I haven't changed it yet.

Sometimes it's desirable to include additional information, e.g. for
GBIF it would be good to know the source taxonomy, or for Silva it
would be good to know the Genbank/EBI accession id.
