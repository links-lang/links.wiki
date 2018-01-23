NOTE: Since the move to jbuilder/Dune, the release checklist has changed. New one below!

The new release pipeline uses `topkg`. Everything should be set up such that you can just do the following release pipeline:

  1. Do the [[Pre-release sanity checking]]
  2. Update `CHANGES.md` with the new version. Please follow the existing format exactly.
  3. `topkg tag`, which will extract the version number out of `CHANGES.md` and create a new tag
  4. `topkg distrib`, which will build the archive
  5. `topkg publish distrib`, which will push the release to GitHub
  6. `topkg opam pkg`, which will create an opam package
  7. `topkg opam submit`, which will submit the release to opam.
  8.  Bump version number in `basicsettings.ml` (REPL header)

# Troubleshooting

## Stack overflow during `publish` stage

For some reason, odoc doesn't like our codebase at the moment. My guess is the outdated preprocessing stuff. In any case,  at the moment ensure you're running `topkg publish distrib` instead of just `topkg publish`.

## "No package delegate found"

Ensure that the `homepage` field is set to a GitHub URL.

## Some other error

Take a deep breath, have a stiff drink, and prepare for an adventure.