The National Archives base Docker images are designed to serve as a starting point for all containerised applications in The National Archives. These base images:

- extend the official Python images
- include common tools used within TNA (Poetry, nvm, Gunicorn, Uvicorn)
- don't run as the `root` user
- work with the [Python frameworks used within TNA](https://nationalarchives.github.io/engineering-handbook/technology/backend/python/#frameworks) (Flask, Django and FastAPI)
- contain healthcheck definitons
- work for a number of preset environments
- can be customised in terms of their thread counts, worker numbers, log levels etc.
- can build any NodeJS assets as part of their build process
- are linted with [hadolint](https://github.com/hadolint/hadolint) and [shellcheck](https://www.shellcheck.net/)
- can start up development NodeJS scripts to build assets in the background

## Images

There are three main flavours of image:

- `tna-python`
- `tna-python-django`
- `tna-python-dev`

## Versions

| Version     | Purpose                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------- |
| `vX.Y.Z`    | [Semantically versioned](https://semver.org/) stable releases                            |
| `latest`    | The latest stable release                                                                |
| `preview`   | The most recent build of the `main` branch which could include new and unstable features |
| `feature-x` | An image based off a `feature/x` branch                                                  |