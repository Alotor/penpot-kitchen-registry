# Penpot Kitchen registry

`registry.yaml` lists the experiments installed in the Penpot Kitchen
build: for each one, its repository URL, its folder there and a pinned
commit. Pushing here is shipping: whoever can push to this repository
decides which experiments reach users.

The Kitchen tools in Penpot's repository (`kitchen/`) read this file
and fetch each repository themselves. To work on an experiment, list
your local clone of its repository in Penpot's
`tmp/kitchen/checkouts.yaml` and set its commit to `working-tree` here,
locally.
