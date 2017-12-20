Steps to perform when preparing a stable release of Links
* assign a new version number that is higher than the previous one ane bump version numbers in `basicsettings.ml` (REPL header) and `opam` file
* update `CHANGELOG` with the list of changes in new release
* make sure that description of installation process in `INSTALL` file is up-to-date.
* tag commit that was actually used to make a release. Use `git tag -a CODENAME_VERSION` to create an annotated tag. Replace `CODENAME` and `VERSION` with appropriate values, eg. `gorgie_0_6`.
* do the [[Pre-release sanity checking]]
* run `opam-publish prepare https://github.com/links-lang/links/archive/<RELEASE_TAG>.tar.gz`
* follow instructions from opam-publish
