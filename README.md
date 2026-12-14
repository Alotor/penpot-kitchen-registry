# Penpot Kitchen registry

`registry.yaml` lists the experiments installed in the Penpot Kitchen
build: for each one, its repository, its folder there and a pinned
commit. Pushing here is shipping: whoever can push to this repository
decides which experiments reach users.

The Kitchen tools in Penpot's repository (`kitchen/`) read this file.
They expect the experiments repository (`penpot-experiments`) cloned
next to this one.
