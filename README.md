# Penpot Kitchen registry

`registry.yaml` lists the experiments installed in the Penpot Kitchen
build: for each one, its repository URL, its folder there and a pinned
commit. Pushing here is shipping: whoever can push to this repository
decides which experiments reach users.

The Kitchen tools in Penpot's repository (`kitchen/`) read this file
and fetch each repository themselves.

To work on an experiment, replace its entry locally with one that reads
a folder on disk, for example your clone of the experiments repository:

```yaml
  - id: file-sort
    local: ../penpot-experiments/file-sort
```

The developer tool weaves the folder as it is and again on every change.
A new experiment can start this way before it is in any repository.
Release builds leave local entries out, so put the entry back to its
repository, path and pinned commit before pushing.
