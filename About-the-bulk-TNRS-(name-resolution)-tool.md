This tool will build and save a "name set" archive that includes all input files (lists of names in expected formats), output files (original vs. mapped names, in expected formats), and a JSON document that captures details of the mapping process to date, including

 - number of duplicate names squashed into one, and possibly the test for duplicate names:
   - trimmed/normalized whitespace? 
   - removed capitalization? 
   - forced diacritical characters to their Latin-1 or ASCII equivalents?
 - name mapping hints (same as in OTU mapping in curation tool)
   - taxonomic search context (e.g. "All life", "Mammals")
   - use exact or fuzzy matching
   - regexp substitutions to remove numeric ids, lab-specific identifiers, etc.

Where possible, this JSON file will use Nexson conventions, but without some of the Badgerfish cruft required for NEXML conversion. For example, mapping hints would use this streamlined version (compare to [the more elaborate source Nexson](#)).

```json
"nameMappingHints": {
    "description": "Aids for mapping listed names to OTT taxa", 
    "searchContext": "All life",
    "useFuzzyMatching": true,
    "substitutions": [
        {
            "active": true, 
            "old": ".*group ",
            "new": "", 
            "valid": true
        }, 
        {
            "active": false, 
            "old": ".* ([A-Z][a-z]+ [a-z.]+ [A-Z 0-9]+)$",
            "new": "$1", 
            "valid": true
        }, 
        {
            "active": true, 
            "old": ".* ([A-Z][a-z]+ [a-z.]+ [A-Za-z 0-9]+)$",
            "new": "$1", 
            "valid": true
        }
    ],
}
```
