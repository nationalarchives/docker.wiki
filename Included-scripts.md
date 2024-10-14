# Scripts included in the Docker images

## `tna-build`

1. Checks for the presence of `pyproject.toml` and `poetry.lock` files
1. If `$NPM_BUILD_COMMAND` is defined, run `tna-node "$NPM_BUILD_COMMAND"` (See [tna-node](#tna-node))
1. Installs `gunicorn`, `uvicorn`, `uvicorn-worker`
1. Installs `tool.poetry.dependencies` from `pyproject.toml`
    - `tna-python-dev` image also installs `tool.poetry.group.dev.dependencies`
1. In `tna-python-django`, collect all static assets if `django.contrib.staticfiles` is used

## `tna-node [command]`

1. Checks for the presence of `package.json`, `package-lock.json` and `.nvmrc` files
1. Sets the Node version to that defined in `.nvmrc`
1. Installs Node dependencies from `package.json`
1. Runs the passed `[command]` as `npm run [command]` (e.g. `build` from in `package.json`)

## `tna-run [-a] [application]`

1. In `tna-python-django`, run all database migrations
1. If `$ENVIRONMENT` is set to `develop` and `$NPM_DEVELOP_COMMAND` has been defined then run `tna-node "$NPM_DEVELOP_COMMAND"` (See [tna-node](#tna-node))
1. Calculate the default worker and thread count based on the number of CPU cores
1. If `$ENVIRONMENT` is set to `develop`:
    1. If Django is installed, run the Django development server
    1. Else if Flask is installed, run the Flask development server
    1. Else if FastAPI is installed, run uvicorn with reloading
    1. Else run the applciation through gunicorn with reloading using the async worker if the `-a` flag is passed
1. Else for any other environment, start `gunicorn` with values appropriate to the environment taking into account any overrides