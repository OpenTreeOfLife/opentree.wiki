Edits to studies result in a new commit on a "work in progress" branch of the `phylesystem-#` repository.
The current automated merge rule is: Only merge the changes to the master branch if the study has not changed along the master branch since the parent of the new commit.

If this condition is not met, the curator will see a message such as: 

> Merge needed - <SOME SHA HERE>
> Your changes were saved, but an edit by another user prevented your
> edit from merging to the publicly visible location. In the near 
> future, we hope to take care of this automatically. In the meantime,
> please report this error to the Open Tree of Life software team