This page just describes a **proposal**.
The current version of the APIs is the one described on [this page](Open-Tree-of-Life-APIs).
This is intended as a cleaned-up version of [this google-drive doc](https://docs.google.com/document/d/1HTDZijGVWCT2ZKbalRMXvYeiPmYDralyMzFRQHuqsTc/edit).

# Calls

# Data structures

# Non-http interfaces
## Synthetic tree
We plan on developing a *treemachineLITE* tool that will
  act as the server for the `tree_of_life/*` calls mentioned
  above.
Unlike previous versions of the API, this tool will accept
  a specification of the tree structure and synthesis-related
  metadata.
The previous version used a "graph of life" neo4j database
  as its input; that (for all intents and purposes)
  limited us to constructing the tree using neo4j.

We do not anticipate building an http-interface that would
  allow clients to push a new a new version of the synthetic
  tree.
However, we do want to document the interface, so that 
  other people can produce trees and use the *treemachineLITE*
  software to serve `tree_of_life` queries.