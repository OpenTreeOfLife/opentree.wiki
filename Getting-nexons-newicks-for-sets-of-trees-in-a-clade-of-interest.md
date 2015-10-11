This assumes that you have the python library [peyotl](http://opentreeoflife.github.io/peyotl/) installed. You can check out the other tutorials if you want to see how to install and work with this library. 

If we work off the last tutorial ([here](https://github.com/OpenTreeOfLife/opentree/wiki/Getting-information-on-studies-trees-that-intersect-with-a-clade-of-interest)), we may want to get the nexson files associated with the studies that intersect with a particular clade of interest. 

##Getting the nexson file##
You can get the nexson file for each of the studies like so
```
from peyotl.api import APIWrapper
from peyotl.nexson_syntax import create_content_spec, get_ot_study_info_from_nexml, PhyloSchema

a = APIWrapper()
oti = a.oti
ps = a.phylesystem_api
b = oti.find_trees(ottTaxonName='Lonicera')
tree_names = []
for i in b:
    for j in i["matched_trees"]:
        tr = j["nexson_id"]
        st = "_".join(j["oti_tree_id"].split("_")[0:2])
        nexson = ps.get(st)
```

Let's go through each line to see what is happening here. 

The first couple lines are just bringing in what we need from peyotl
```
from peyotl.api import APIWrapper
from peyotl.nexson_syntax import create_content_spec, get_ot_study_info_from_nexml, PhyloSchema
```
The next lines give us access to the api from the oti service, which lets us search for studies and other things and phylesystem service which serves the nexson files.
```
a = APIWrapper()
oti = a.oti
ps = a.phylesystem_api
```
Then the bits before the for loops just do the search we did in the last tutorial where we get the studies that overlap with the taxon name "Lonicera". We also prepare a list variable.
```
b = oti.find_trees(ottTaxonName='Lonicera')
tree_names = []
```
Now for the for loops
```
for i in b:
    for j in i["matched_trees"]:
        tr = j["nexson_id"]
        st = "_".join(j["oti_tree_id"].split("_")[0:2])
        nexson = ps.get(st)
```
The first loop iterates through b, the list of studies with i being a dictionary. The second loop iterates through the list of matched trees in the dictionary. tr will look like this in the first iteration of the loop
```
tree532
```
We wont really need it, but lets you get the tree id. Instead, we will use st to get the nexsons. st looks like 
```
pg_424
```
With this study id, we can now get the nexson from the phylesystem api. This is simply done with 
```
nexson = ps.get(st)
```
The variable nexson can be written to a file if you like, for example like this
```
nexson = ps.get(st)
fl = open(st, "w")
fl.write(nexson)
fl.close()
``` 

[back to the Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials)