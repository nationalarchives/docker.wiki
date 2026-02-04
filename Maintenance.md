## Operating system dependencies

## Keeping everything up-to-date

> Subscribe to all the tools in order to be notified about new releases.

When a new version is released:

1. Change its version in the required place
1. Update the `CHANGELOG.md` by adding the updated resource in "Changed", "Removed", "Fixed" or "Security"
1. The [build workflow](https://github.com/nationalarchives/docker/actions/workflows/build.yml) will be run for the image version called `preview` and the image added to the [container repository](https://github.com/orgs/nationalarchives/packages?repo_name=docker)
1. If ready, [release a new version](#release-a-new-version)

### Operating system packages

If a CVE is raised for a package (see [code scanning results](https://github.com/nationalarchives/docker/security/code-scanning?query=is%3Aopen)), check what versions of the package are available with:

```sh
# Check for the versions of libcurl4 available in python:3.14-slim-trixie
docker run python:3.14-slim-trixie /bin/bash -c "apt-get update; apt list -a libcurl4"
```

## Release a new version

1. Update the `CHANGELOG.md` and specify a version that adheres to [semver](https://semver.org/)
1. Push all changes to `main`
1. [Create a new release](https://github.com/nationalarchives/docker/releases/new) with the version number, ensuring there is a leading `v`
1. The [build workflow](https://github.com/nationalarchives/docker/actions/workflows/build.yml) will be run and the image added to the [container repository](https://github.com/orgs/nationalarchives/packages?repo_name=docker)