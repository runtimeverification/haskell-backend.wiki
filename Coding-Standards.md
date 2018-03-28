## Code Style

1. Project must build with stack
1. Test coverage (aiming for ~80% coverage)
1. Performance tests (using criterion)
1. Provide haddock documentation for at least public APIs
1. Use stylish-haskell to automate formatting as much as possible

We basically follow Johan Tibell's code style

https://github.com/tibbe/haskell-style-guide/blob/master/haskell-style.md

allowing some variations as shown here:

https://github.com/input-output-hk/cardano-sl-style-guides/blob/master/haskell-style-guide.md
https://github.com/serokell/serokell-util/blob/master/serokell-style.md

Here is a style file which can apply *some* of the formatting standards:

https://github.com/serokell/serokell-util/blob/master/.stylish-haskell.yaml

## Repository Management

In general the history of a pull request should tell a reasonable story about
introducing that feature, rather than trying to record an exact history.

Pull request will be rebased on top of master before merging, and then
merged with a merge commit that has no code changes and whose message
includes a link to the pull request (the merge commits are included
rather than just fast-forwarding master so the repository history
shows which commits were part of which pull requests).

These requirements must be met before merging:

### Every Commit

* If a bug is introduced in a new feature and later fixed in the same PR, it must be removed from
history by squashing a fix back into the introduction. The only exception is if you want to document
the bug because you think it was especially tricky, or it is a good demonstration of a problem
in other code or tools. In this case the commit fixing the bug must still be rebased to immediately
follow the commit introducing the bug.

* A PR may not introduce any formatting or whitespace errors. Any noticed must be removed from history.

### PR Tip

* All test in the repository must pass at the tip of the PR.