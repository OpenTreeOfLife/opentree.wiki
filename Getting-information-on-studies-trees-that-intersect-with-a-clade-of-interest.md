Hopefully you have [peyotl](http://opentreeoflife.github.io/peyotl/) installed and if not check [this out](https://github.com/OpenTreeOfLife/opentree/wiki/Getting%2C-installing%2C-and-working-with-peyotl). So I assume that you have a working peyotl and you understand virtualenv (if you use it). 

##Getting information on studies with taxa of interest##
Put this in a file 
```
from peyotl.api import APIWrapper
a = APIWrapper()
oti = a.oti
b = oti.find_trees(ottTaxonName='Lonicera')
```
You will get a list of studies that include the taxon `Lonicera`. If you wanted to search by ottId instead, you simply would change the line to `b = oti.find_trees(ottId=649885)`. `b` will be a list that includes the relevant study ids and for each study, the relevant tree ids. To see that list, you can just add to the file that you have these lines
```
for i in b:
    print i['ot:studyId']
```
which will produce
```
pg_424
pg_422
```
and then you can get the tree ids with this
```
for i in b:
    for j in i['matched_trees']:
        print j['oti_tree_id']
```
which will produce 
```
pg_424_tree532
pg_422_tree531
```

You can check out these studies on the curator here [pg_424](https://tree.opentreeoflife.org/curator/study/view/pg_424) and [pg_422](https://tree.opentreeoflife.org/curator/study/view/pg_422). We are going to look at downloading the files associated with these in the next tutorial.

[back to Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials)