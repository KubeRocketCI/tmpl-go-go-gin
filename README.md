# tmpl-go-gin

KubeRocketCI template for a Go web service built with the Gin framework.

It is a minimal HTTP service with one route, `GET /hello`, and unit tests.

## Stack

| Component     | Version                                 |
| ------------- | --------------------------------------- |
| Go            | 1.27 (`go.mod`)                         |
| Gin           | 1.12                                    |
| Tests         | `go test` with testify                  |
| Runtime image | `alpine:3.22`, runs as `nobody` (65534) |

## Make targets

```bash
make fmt      # go fmt
make vet      # go vet
make test     # go test with coverage.out
make build    # static binary ./go-binary
make run      # run from source on http://localhost:8080
curl localhost:8080/hello
```

## Docker

The Dockerfile copies the prebuilt `go-binary`, so build it first:

```bash
make build
docker build -t tmpl-go-gin .
docker run --rm -p 8080:8080 tmpl-go-gin
```

On Windows or macOS build the binary for Linux: `GOOS=linux GOARCH=amd64 make build`.

## Layout

```
main.go            router and server start
pkg/hello/         message used by the route
main_test.go       route test
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
