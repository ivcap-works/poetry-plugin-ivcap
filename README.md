# poetry-plugin-ivcap

A custom Poetry plugin that adds a `poetry ivcap` command for local and Docker-based deployments.

## Example Configuration

Add to your `pyproject.toml`:

```toml
[tool.poetry-plugin-ivcap]
service-file = "service.py"
service-id = "urn:ivcap:service:ac158a1f-dfb4-5dac-bf2e-9bf15e0f2cc7"
port = 8077
service-timeout = 30  # seconds; exported as IVCAP_SERVICE_TIMEOUT (service-type 'lambda' only)
# docker
# docker-run-opts = { port = 8079 }
```

## Installation

```bash
poetry self add poetry-plugin-ivcap
```

## Usage

```bash
poetry ivcap run
poetry ivcap docker-build
poetry ivcap docker-build --tag v1.2.3
poetry ivcap docker-run
poetry ivcap docker-publish
poetry ivcap service-register
poetry ivcap create-service-id
poetry ivcap tool-register
poetry ivcap job-exec request.json
```

### Command options

**`docker-build --tag <tag>`** sets the image tag for this build. It overrides `docker.tag` in `pyproject.toml`. If neither is set, the short git commit hash is used.

**`service-timeout`** (`pyproject.toml`) sets the service timeout in seconds. It is written to the service description as `IVCAP_SERVICE_TIMEOUT`. It only applies to `service-type = "lambda"`; a warning is printed for other service types.

**`job-exec <request_file> -- [options]`** submits a job defined in a JSON request file. Options after `--` are:

| Option | Default | Description |
| --- | --- | --- |
| `--timeout N` | `5` | Seconds to wait for a result; `0` returns without waiting |
| `--stream` | off | Stream job events as they arrive |
| `--with-result-content` | off | Accepted but currently has no effect; result content is always requested |
| `--max-lines N` | `25` | Maximum lines printed per event; `0` for no limit |
| `--raw-events` | off | Print the raw SSE events |
| `--auth-token TOKEN` | | Use this token instead of the current IVCAP login |

For example:

```bash
poetry ivcap job-exec request.json -- --stream --max-lines 0
```

To get help on the currently installed version
```
% poetry ivcap

IVCAP plugin

Supporting the development of services and tools for the IVCAP platform

Available subcommands:
    run                 Run the service locally
    docker-build        Build the docker image for this service
    docker-run          Run the service's docker image locally
    docker-publish      Publish the service's docker image to IVCAP
    service-register    Register the service with IVCAP
    create-service-id   Create a unique service ID for the service
    tool-register       Register the service as an AI Tool with IVCAP

Example:
  poetry ivcap run

Configurable optiosn in pyproject.toml:

  [tool.poetry-plugin-ivcap]
  service-file = "service.py"  # The Python file that implements the service
  service-file = "service.py"
  service-id = "urn:ivcap:service:ac158a1f-dfb4-5dac-bf2e-9bf15e0f2cc7" # A unique identifier for the service

  docker-build-template = "docker buildx build -t #DOCKER_NAME#  ."
  docker-run-template = "docker run -rm -p #PORT#:#PORT#"
```

## Development

### Test the plugin as part of the "global" installed poetry

```shell
poetry self remove poetry-plugin-ivcap
poetry self add -e $PWD
poetry self show plugins
```


Switch back:

```
poetry self remove poetry-plugin-ivcap
poetry self add poetry-plugin-ivcap@latest
```

### Build the Plugin Package

```bash
poetry build
```

This creates .whl and .tar.gz files in the dist/ directory.

### Publish to PyPI

Create an account at https://pypi.org/account/register/

Add your credentials:
```bash
poetry config pypi-token.pypi <your-token>
```

Publish:
```bash
poetry publish --build
```

### Optional: Test on TestPyPI First

To verify your setup without publishing to the real PyPI:

```bash
poetry config repositories.test-pypi https://test.pypi.org/legacy/
poetry publish -r test-pypi --build
```

Then test installing via:

```bash
poetry self add --source test-pypi poetry-plugin-deploy
```
