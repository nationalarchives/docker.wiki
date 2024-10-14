# Build Docker images in GitHub Actions

Use the [Docker build scripts](https://github.com/nationalarchives/ds-docker-actions) in your GitHub Actions to build images.

This script:

- runs the `Dockerfile` through [hadolint](https://github.com/hadolint/hadolint) ignoring rules `DL3045` and `DL3007`
- builds the image and tags it with the provided version
- optionally tags the image with `latest`
- pushes the image to the container repository of the current project