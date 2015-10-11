This assumes that you have the python library [peyotl](http://opentreeoflife.github.io/peyotl/) installed. You can check out the other tutorials if you want to see how to install and work with this library. 

If we work off the last tutorial ([here](https://github.com/OpenTreeOfLife/opentree/wiki/Getting-information-on-studies-trees-that-intersect-with-a-clade-of-interest)), we may want to get the nexson files associated with the studies that intersect with a particular clade of interest. 

##Getting the nexson file##
You can get the nexson file for each of the studies like so
```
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

[back to the Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials)