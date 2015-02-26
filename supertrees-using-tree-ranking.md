## Constructing supertrees from trees with ranks

As of 26-Feb-2015 some of us (MTH and EJM) are pursuing
supertrees via "ranked trees on a taxonomic scaffold" as a strategy.

## General background on how the supertree relates to the Open Tree of Life project
The overall goal of the project is to summarize what is known about phylogenetic relationships in a transparent manner with a clear connection to analyses and the published studies that support different clades.
Comprehensive coverage of published phylogenetic statements is a *very* long term goal which would require work from a large community of biologists.
The short-term goal for the supertree presented on the [tree browser](https://tree.opentreeoflife.org) is to summarize a small set of well-curated inputs in a clear manner.

We hope that this tree (and its many deficiencies) will inspire biologists to help fix the tree by alerting us to relevant phylogenetic statements that are missing in our set of inputs or contributing to the Open Tree effort in other ways.
We have built tools to support 2 types of feedback:
  1. [Our phylogenetic study curator tool](https://tree.opentreeoflife.org/curator) for adding new input trees. 
  2. Clade-linked issue reports. Click on "See comments" on a node of the tree, [such as the Tetrapoda node](https://tree.opentreeoflife.org/opentree/argus/otol.draft.22@2983033/Tetrapoda) to see a conversation that is tied to a particular phylogenetic grouping. Full issue-tracking features for that conversation (e.g. notifications, authenticated comments, tagging, closing of the issue) are supported using GitHub issues system. [This issue on GitHub](https://github.com/OpenTreeOfLife/feedback/issues/58) contains the thread about the groupings shown at the Tetrapoda node linked above.

Of course, emailing comments is another way to provide feedback (see the [opentreeofliife group](https://groups.google.com/forum/?fromgroups&hl=en#!forum/opentreeoflife) for general comments and this [list for software issues](https://groups.google.com/forum/?fromgroups&hl=en#!forum/opentreeoflife-software)).


## Requirements of the supertree operation
*Note*: MTH put together this list. #3 may not be agreed upon by all participants.

  1. produce a full supertree: The set of taxa associated with leaves of the supertree is the set of "terminals" in the taxonomic input.
  2. the tree should display (in the sense described [here](https://github.com/OpenTreeOfLife/treemachine/wiki/MaxWeightOfInputTreeEdgesDisplayed)) as many edges from the curated input trees as possible . If the scoring criterion was a count of the number of groupings, then this would surely by an NP-hard problem **REF needed**. 
    1. *ranked trees property*: For simplicity of implementation, we use a tree-based ranking system to resolve conflicts for simplicity.
    2. *taxonomy last property*: the taxonomy is the lowest ranked input
  3. Display no unsupported groupings *sensu* the definition describe [in this doc](https://github.com/OpenTreeOfLife/treemachine/blob/nonsense-1/nonsense/iteb_support_theorem.md).
  4. *this one definitely needs some work:* we might want some statement about the placement of groups that appear in only one source tree. Perhaps: when there is a large set of attachment points to which a group can be attached and still display the same set of input tree edges, then the group should be attached at the point closest to the root that is consistent with these displayed set.  This placement is in the spirit of the Adams consensus (see this [nice write up by Rod Page](http://taxonomy.zoology.gla.ac.uk/rod/cplite/ch4.pdf); for a more mathematical discussion, see [this excellent review by David Bryant](http://www.maths.otago.ac.nz/~dbryant/Papers/03ConsensusAMS.pdf)) of all of the attachment points.

#### other assumptions:
  1. the tips of all input trees have been mapped to a common taxonomy (a pruned version of OTT in our case),
  2. if more than one species maps to the same OTT ID, then the tree has been pruned until this is not the case.
  3. if a tip maps to a higher taxon in OTT and another tip in the tree maps to taxon within the higher taxon, then one of the tips has been pruned (process repeated until the condition no longer applies).
  4. labels of internal nodes in the input phylogeny are ignored by the supertree algorithm.
  5. any redundant nodes (nodes of out-degree=1) have been suppressed.
  6. all trees are rooted.

The taxonomic input is a pruned version of OTT created by reading in OTT (2.8) and pruning taxa that have certain flags **Needs documentation!**

### Preprocessing: mapping to deepest taxon
#### The tip-as-deepest-taxon-exemplar approach

One very important processing step that treemachine does is [remapping a tip in a tree to the deepest taxon](https://github.com/OpenTreeOfLife/treemachine/blob/da4f461faf27d69407ff352236b212b647a68753/src/main/java/opentree/GraphImporter.java#L330) that it could be considered to exemplify.
MTH does not know if this step is discussed in any publication.

Operationally, this step consists of finding the deepest node in the taxonomy that is an ancestor of the tip's taxonomic label, but which is not an ancestor of any taxa that are the "outgroup" of that leaf with respect to the input tree.

To understand why this is important, consider the following inputs:

The highest ranked tree: <img src="http://phylo.bio.ku.edu/ot/st/7.png" alt="tree7" height="150"></img>
The second tree:
<img src="http://phylo.bio.ku.edu/ot/st/8.png" alt="tree2" height="150"></img>

And the taxonomic tree: 
<img src="http://phylo.bio.ku.edu/ot/st/9.png" alt="tree2" height="150"></img>

Note that the phylogenetic inputs have no overlap in their leaf sets.
Thus, directly applyting the tree ranking score criterion (called WSITED on [this page](https://github.com/OpenTreeOfLife/treemachine/wiki/MaxWeightOfInputTreeEdgesDisplayed)) to these inputs would return the following "phylo-only" tree.

phylo-only solution: <img src="http://phylo.bio.ku.edu/ot/st/11.png" alt="phyloonly" height="150"></img>

That solution displays both of the groups from the input phylogenies, but lacks any of the 3 higher level taxa from the taxonomic input.

Because of the treemachine remapping to the deepest exemplified taxon. To do this, we note that `A1` (in the first tree is the only representative of group `A` in that tree. Thus, we could view the leaf that a curator has mapped to taxon `A1` as (narrowly) merely making a statement about that species. Or we could view it as making a statement about the entire group `A`.  Moving one further node back in the taxonomy would reach a taxon `A+B+C`; this taxon is represented multiple times in tree 1 (by different tips). Thus, the deepest taxon that uniquely maps to `A1` is the group `A`; treemachine would interpret the input tree as if it were mapped to `A`. This procedure would preprocess the inputs to:

The highest ranked tree: <img src="http://phylo.bio.ku.edu/ot/st/remapped7.png" alt="remapped7" height="150"></img>
and the second tree :
<img src="http://phylo.bio.ku.edu/ot/st/remapped8.png" alt="remapped8" height="150"></img>

When viewed in terms of the deep taxon exemplified, the first and second tree are now seen as in conflict. 
Using the tree ranking, the former is preferred. This leads to a "skeleton" of the phylogeny that looks like tree 1. Onto that backbone, the taxonomy can fill out the tip labels. Thus the "tip-as-deepest-taxon-exemplar solution" is:

<img src="http://phylo.bio.ku.edu/ot/st/deepest-exemplifies.png" alt="taxon as exemplar" height="150"></img>

#### Which to prefer "phylo-only" or "tip-as-deepest-taxon-exemplar" ?
Frustratingly, it is probably not the case that one of these strategies is always best.
Treemachine's "tip-as-taxon-exemplar" approach allows many more trees to make overlapping statements, so it leads to correctly highlighting the conflict in many cases.

##### An intrepretation of the case that is an argument for "tip-as-deepest-taxon-exemplar" strategy:
Imagine that A1 and A2 were the chimps *Pan troglodytes* and *Pan bonobo* respectively; B1 and B2 were two species in the genus *Equus* (horses); and C1 and C2 were two lemmings (cute little things in the genus *Lemmus*).  If that were the case, then the taxonomy would have many more level in this case, but the deepest-taxon-exemplified by the leaves would be something like Primates, Perissodactyla, and Rodentia. It is highly unlikely that the taxonomic understanding of the tips is so wrong that these deeper groups are not monophyletic with respect to these tips. Clearly this would be a case of two phylogenies conflicting with respect to the relationships between Primates, Rodents, and Perissodactyls. The "phylo-only" solution would imply that *Pan troglodytes* is more closely related one of the *Equus* species than it is to *Pan bonobo*. Which is just silly.

##### An intrepretation of the case that is an argument for "phylo-only" strategy:
However, if the phylo-only solution is an appealing one if the tips are all closely related species in some poorly studied taxon with  lots of "wastebin" groups.
For example, if all 6 species were in the notoriously difficult [Lygosominae group](http://en.wikipedia.org/wiki/Lygosominae) of skinks, then we might be much happier to believe that the phylo-only solution is a better statement of what we know. Based on the phylogenetic estimates, we *can* make some statements about the species that have been sampled in a phylogeny. All other members of these problematic "taxa" probably  *should* simply be attatched as a polytomy at the base of the phylo-only solution. The phylo-only solution reveals the fact that A, B, and C are not monophyletic taxa; so we need more phyloegenetic estimates that cover these species.

###### Possible modification of the "deepest taxon" rule
One could imagine counting the intervening number of higher taxa to decide which of these approaches should be used. That could lead to some easy rule like "you can remap back some number, `X`, levels in the taxonomy, but no more." So this would be a deeper taxon rule. This sounds arbitrary, too sensitive to the taxonomic input, and not terribly transparent (unless you are staring at the taxonomic tree when interpreting the synthetic tree) to MTH. So (as of the initial writing on 9-Feb-2015) this does not seem worth pursuing.

### Proposal for preprocessing step 1: remap tips to deepest uncontested taxon which they exemplify.
This would entail:
  1. reading in the taxonomy,
  2. reading in each of the input trees (with no remapping of leaves to deeper taxa)
  3. flagging an each taxon for which there is some conflict (at least one tree disagrees with the monophyly of the group). Mark these taxonomic nodes as "contested taxa" 
  4. reprocessing the tips of the input trees and remapping each leaf by moving to higher taxon that the leaf could exemplify (as treemachine does), but with the modification that the remapping stops at a taxon if the parent of the taxon is a "contested taxon".

Note that this would not have any special abilities to force the mapping into the preferred interpretation of taxonomic labels. Getting that right on a consistent basis seems to involve some biological knowledge about the trustworthiness of the taxonomy.

If the tips in the example above were from wastebin groups, then this proposal would not detect the problem. In the inputs above there is no evidence of non-monophyly of A, B, or C in any single input tree (the evidence of non monophyly is in the phylo-only solution).  So in the example above, the "remap tips to deepest uncontested taxon" approach would be the same as the "remap tips to deepest taxon."

On the positive side, adopting the "remap tips to deepest uncontested taxon" approach to supertrees would mean that any cases of the taxonomy of wastebin groups being taken to seriously has an obvious, data curation response: "Someone, please add a tree that provides evidence for the non-monophyly of the taxa". If someone added such a tree, then the next run of the supertree algorithm will see the conflict, and would treat the input labels of these 2 trees differently - they would stay tied to taxa closer to the species names that the study curator mapped the tips to.

### Preprocessing step 2: pruning tips mapped to non-monophyletic groups.
Note that the tips of the input trees need not be mapped to a terminal taxon in the pruned OTT.
The interpretation of such tips is not always clear. We assume the following of a tree, `t`, that has a tip mapped to a higher taxon `Y`:

  * The presence of a `Y` as a tip in `t` should **not** be taken as evidence of the monophyly of the taxon.
  * If building the supertree with all of the inputs except for the fact that `Y` is pruned from `t` returns a supertree in which `Y` is monophyletic, then we say that the analysis supports the monophyly of `Y`. Note that, in many cases, this might be easy to check by performing small scale synthesis only trees that support or reject the monophyly of `Y`.
  * If the analysis without `Y` in `t` supports the monophyly of `Y`, then replacing `Y` with a polytomy of all of the contained tips under `Y` conveys the same phylogenetic information as `t` with the exception of the fact that the "taxonomically expansion" appears to provide support for monophyly.
  * If the analysis without `Y` in `t` rejects the monophyly of `Y`, then the input tree with `Y` as a tip label is difficult to interpret. We assume in these cases, it is acceptable to prune `Y` off of tree `t` because that information from `t` about this group of species is ambiguous.



#### Proposal for preprocessing step #2: prune tips mapped to contested taxa
We will consider adopting a more aggressive form of pruning to avoid ambiguous inputs: if any of the phyloenetic trees reject the monophyly of the taxon `Y`, then we will prune `Y` from `t`. In other words, if (based on the trees other than `t`), `Y` is a "contested taxon", then we will prune `Y` when processing `t`. This decision is convenient, but also justifiable because the algorithm has detected that there is some controversy about the meaning of the input.

If no tree rejects the monophyly of the taxon, then the taxonomy will support its monophyly. So the lack of reject of monophyly by a phylogenetic input implies support for monophyly from the full analysis (which includes the taxonomic tree). 

If a tip is mapped to a non-leaf taxon, and it is not pruned, then it will be subjected to the "remap to deepest uncontested taxon" rule described as preprocessing step 1.

## Algorithmic implications
The strong preference for grouping based on tree-ranking simplifies the supertree construction problem considerably.


### Conjecture 1: The set of equally optimal trees (A) can be expressed as a forest of rooted phylogenetic networks, but (B) may not necessarily be expressable as a tree.

*Note*: Retained for the sake of posterity, but part (A) conjecture is **false**. 
See https://github.com/OpenTreeOfLife/opentree/wiki/phylogenetic-graphs for discussion of the counter example. Also note that the modified statement is "The set of equally optimal trees (A) can be expressed as a *set of graphs* each of which is a forest of rooted phylogenetic networks, but..."

We will use the phrase "phylogenetic graph" to refer to a direct graph in which each connected component in which each connected component is a phylogenetic network (contains no directed cycles). 

One can think of an incompletely resolved tree (a tree with polytomies) as representing the set of trees that can be obtained by fully resolving the polytomies (but retaining all groupings in the original trees).

The proof of (B) is straightforward. Consider the inputs:

<img src="http://phylo.bio.ku.edu/ot/st/1.png" alt="tree1" height="200"></img>
<img src="http://phylo.bio.ku.edu/ot/st/2.png" alt="tree2" height="150"></img>

The follwing set of trees that can be produced by taking the union of all resolutions of both of these trees:

<img src="http://phylo.bio.ku.edu/ot/st/3.png" alt="tree3" height="200"></img>
<img src="http://phylo.bio.ku.edu/ot/st/4.png" alt="tree4" height="200"></img>

Or by the phylogenetic network:

<img src="http://phylo.bio.ku.edu/ot/st/5.png" alt="network5" height="200"></img>

But not by the set of all trees that resolve the:

<img src="http://phylo.bio.ku.edu/ot/st/6.png" alt="tree6" height="200"></img>

or any other tree because no tree displaying the rooted triplet `((A,C),B)` is a valid solution.

We hope to prove part (A) of the conjecture by describing an algorithm.



Retained for the sake of posterity, but part (A) conjecture is **false**. 
See https://github.com/OpenTreeOfLife/opentree/wiki/phylogenetic-graphs

#### old text of conjecture #1

### Terminology: "phyloreference placement"
Consider the case of an clade or single tip referred to as `X` is present in an input tree, `t`, but:

  1. no taxa assigned to `X` a have been added to a directed phylogengetic network, `N`, and
  2. `N` has all of the other taxa from in `t` a connected component.
  3. the edge that connects `X` to the rest of `t` is not a edge adjacent to a root with out-degree=2. 

The procedure that we will call "phyloreference placement" of `X` consists of:
  1. generating a phylogenetic definition of the node or edge that `X` attaches to in `t` which uses as designators all of the relevant leaf taxa `t` except the taxa under `X`. This could be the definition of an edge (if the parent of `X` is bifurcating, or a node if the parent of `X` is a polytomy). In the case of a node definition the phyloreference is a statement of all of the taxa that descend from the node. For an edge definition, the descendant taxa of the edge and the "outgroup" are all included in the definition.
  2. looking for a corresponding edge, path, or node in `N` based on the definition:
    1. if an edge is found, `X` is added to the `N` creating a parent for it that bisects the edge;
    2. if a node is found, then it is treated as the parent to `X`
    3. if a path is found, then `X` is attached by creating a loop from the start node of the path to the end node and and adding a parent for `X` along that path.
    4. if the object defined by the phyloreference for `X` does not exist, then the descendant leaf set of the grandparent of `X` is calculated. The LICA of these leaves in `N` will serve as the parent of the `X` when it is attached to the graph.

### Conjecture 2: The procedure "prune off singletons, infer the graph, then use 'phylogenetic placement' to add the singletons" finds the optimal solution.

If there exists a node `X` in one input trees, `t` such that all of the leaves correspond to taxa which are not found in any of the of the input trees other than `t`, then we call the group defined by `X` a "single-source clade" or a "singleton."


If we were to find the phylogenetic graph that represents the optimal solution it would be identical to the solution that one could obtain by:
  1. pruning the single-source clade from the input tree,
  2. finding the optimal phylogenetic graph for the pruned inputs,
  3. using phyloreferencing placement to attach `X` to the graph.

### Conjecture 3: Building the phylogenetic graph by adding one tree at a time (in rank order) produces the optimal solution.

Because of the strong preference for groupings from trees of high importance, the algorithm does not need to consider the downstream consequences of adding a split.
A greedy approach works because the addition of weight to the score from satisfying one edge from a high importance tree is larger than the score benefit from adding *all* of the groupings from trees of lower importance.

*note conjecture 4*: should also demonstrate that the order that you try to add groups from within the same tree does not have side effects - in the sense that any order of additions of groups from a tree to a network will result in the same output. This seems intuitive because all of the groupings within the same tree are compatible. But I am not certain if it holds, given that we are adding to phylogenetic network (rather than a tree). 

**NOTE** (MTH 26-Feb) turns out that conjecture 4 is not true. The A, B, C example discussed above in "The tip-as-deepest-taxon-exemplar approach" is a counter example. **END NOTE**

## technical links
See [this page](https://github.com/OpenTreeOfLife/treemachine/wiki/MaxWeightOfInputTreeEdgesDisplayed) for one discussion of a scoring criterion which MTH thinks could be viewed as a criterion that the automated "tree synthesis" attempts to solve.
This page will discuss some algorithmic considerations about this style of synthesis.


