The National Archives base Docker images are designed to serve as a starting point for all containerised applications in The National Archives. These base images:

- extend the official Python images
- include common tools used within TNA (Poetry, nvm, Gunicorn, Uvicorn)
- don't run as the `root` user
- work with the [Python frameworks used within TNA](https://nationalarchives.github.io/engineering-handbook/technology/backend/python/#frameworks) (Flask, Django and FastAPI)
- contain healthcheck definitons
- can be customised in terms of their thread counts, worker numbers, log levels etc.
- can build any NodeJS assets as part of their build process
- are linted with [hadolint](https://github.com/hadolint/hadolint) and [shellcheck](https://www.shellcheck.net/)
- can start up development NodeJS scripts to build assets in the background

## Images

There are two main of images:

- `tna-python` - For generic Python applications (production)
- `tna-python-dev` - A drop-in replacement for `tna-python` in development environments

**⚠️ `tna-python-dev` should not be used in production. ⚠️**

## Versions

| Version     | Purpose                                                                                                                                                               |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `x.y.z`     | A specific [semantically versioned](https://semver.org/) release (e.g. `1.2.3`)                                                                                       |
| `x.y`       | The latest version of the minor `x.y` releases (e.g. `1.2` will be the latest `1.2.z` build)                                                                          |
| `x`         | The latest version of the major `x` releases (e.g. `1` will be the latest `1.y.z` build)                                                                              |
| `latest`    | The [latest release](https://github.com/nationalarchives/docker/releases)                                                                                             |
| `preview`   | The most recent build of the `main` branch which contains [new and unreleased features](https://github.com/nationalarchives/docker/blob/main/CHANGELOG.md#unreleased) |
| `feature-x` | An image based off a `feature/x` branch                                                                                                                               |

```mermaid
graph TD;
    feature --> preview;
    preview --> latest;
    preview --> x.y.z;
    preview --> x.y;
    preview --> x;
```