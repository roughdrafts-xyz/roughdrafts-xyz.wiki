## Useful libraries

### [gift - npm](https://www.npmjs.com/package/gift)

Provides a conveinent interface to git. We can have open workspaces on the server without too much worry because a clone of a bare repo on the same machine is actually entirely done through symlinks.

### Plan for group permissions

Some sort of database will probably hold the actual group permissions, but git hooks will handle everything else. This should allow using the git client as a way to use the service without having to use the frontend.