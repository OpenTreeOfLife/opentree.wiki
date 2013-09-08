### Software potential requirements (any replicant)

1. Must host up to 20000 (?) mutable objects ranging in size up to 100 Mbyte (when uncompressed).
1. Must have basic version control features: past versions of each object; commits (change sets) and commit messages; commit tags.
1. Two modes of access: (a) 'raw' mode (read or write object using platform-specific HTTP calls), (b) 'layered' mode (read or write using opentree-specific(?) platform-independent HTTP calls).

### Hosting potential requirements (production instance)

1. Objects must be accessible in 'raw' mode even when there are no opentree-managed servers running.  (That is, everyone on the opentree project can disappear or become delinquent or broke, and the world will still be able to access or fork the content; and also change the content (as hosted), if there is a cooperating party with sufficient privileges.
1. Plan needs to be in place for contingency of destitution (e.g., service could be "free")
1. Plan needs to be in place in case of problem with hosting service: if it ends operation, changes incompatibly, changes price so that service becomes too expensive, or quality degrades to an unacceptable level
