## Getting OTS

- The easiest option is to download the latest build from the [Releases](https://github.com/Luzifer/ots/releases) page.
- You also can use the Docker image provided at `luzifer/ots:latest` or `luzifer/ots:<version>`

### Building from Source

In order to do a local build you need to have [NodeJS LTS](https://nodejs.org/en) and [latest Golang](https://go.dev/dl/) installed.

Execute the `build-local` target using `make`:

```console
$ make build-local                # Dynamically linked
$ CGO_ENABLED=0 make build-local  # Statically linked
```