Steps to perform when preparing a stable release of Links
* update `CHANGELOG` with the list of changes in new release
* make sure that description of installation process in `INSTALL` file is up-to-date.
* **TODO:** _describe how to upload to OPAM_
* assign a new version number that is higher than the previous one
* tag commit that was actually used to make a release. Use `git tag -a CODENAME_VERSION` to create an annotated tag. Replace `CODENAME` and `VERSION` with appropriate values. For next stable release the tag will be `gorgie_0_6`.

After the release:
* decide on a new codename