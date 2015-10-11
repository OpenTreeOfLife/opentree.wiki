Hopefully you have [peyotl](http://opentreeoflife.github.io/peyotl/) installed and if not check [this out](https://github.com/OpenTreeOfLife/opentree/wiki/Getting%2C-installing%2C-and-working-with-peyotl). So I assume that you have a working peyotl and you understand virtualenv (if you use it). 

##Getting a section of the synthetic tree##
To get a section of the synthetic tree as a newick is quite simple. If you have the ott_id (see [this](https://github.com/OpenTreeOfLife/opentree/wiki/Searching-the-taxonomy) tutorial to get that), then you can just use this procedure
```
def get_synth_tree_bit(ott_id):
    tm = APIWrapper().treemachine
    x = tm.get_synthetic_tree(format='newick',ott_id=ott_id,max_depth=1)
    return x
```


[back to Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials)