## Project Goal

Provide roleplayers with a ulti-tenant wiki service with pull requests, groups, and interwiki interaction. Eventually, communicate on ipfs or activitypub. Likely using noosphere's orb protocol to make it all work.

## Useful libraries

### [gift - npm](https://www.npmjs.com/package/gift)

Provides a conveinent interface to git. We can have open workspaces on the server without too much worry because a clone of a bare repo on the same machine is actually entirely done through symlinks.

## Plan for group permissions

Some sort of database will probably hold the actual group permissions, but git hooks will handle everything else. This should allow using the git client as a way to use the service without having to use the frontend.

## Overall plan

- Build on top of gitea, it has an incredibly powerful API & oauth2 provider. This is fine. Who cares. Be a client for a client. People that prefer gitea can use gitea. We're just adding more specific security features, higher multi-tenancy, and a specific interface to appeal to a specific type of user. (Also has a [node&js client](https://github.com/anbraten/gitea-js))
- Use create-react-app or preact. Create-react-app would provide the most familiar interaction for any new developers joining the project. Preact would offer a PWA by default interface. Next.js would probably be a lot hardier and its got more of an existing existence.
- Probably use isomorphic-git on the frontend so that we can have a very familiar interface on the client and server and then just use built-in git features like pushing, pulling, branching, etc on the frontend and have it operate how git normally does with the local working directory. This can operate alongside the idea of the draft caching provided by something like localforage.

## Implementation Concepts

- We can probably do interwiki editing and pull requests more simply and closer to the original [Sigil design document](https://gist.github.com/kinostl/920103fd1fc03cda341f74a58ecd1073) by using [git's email services](https://git-scm.com/book/en/v2/Appendix-C%3A-Git-Commands-Email) and sending emails internally?