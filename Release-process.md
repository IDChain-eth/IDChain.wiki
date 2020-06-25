# Releases
IDChain closely follows the original go-ethereum release cycle. Whenever there is a new release of geth, we will release a new version of idchain based on the new geth release.

## Versioning
The version of idchain-geth shall be the geth release version, prefixed with `idc`, e.g. `idc1.9.15-stable`

## Release procedure
When there is a new release tagged in a go-ethereum release branch:
 1. create a pull request to merge the geth release branch into the according brightID release branch. Example: Pull request https://github.com/BrightID/IDChain/pull/3 merges the branch `/release/1.9` of go-ethereum into `/release/1.9` of IDChain.
 1. merge pull request
 1. prefix upstream version string with `idc`
 1. create a version tag matching upstreams tag version. Example: if geth has tagged the release `v1.9.13`, we create a tag `idc1.9.13`)

