# tlog

Structured logging for Go, built on Zap, with Gin middleware, a GORM adapter, context fields and rotating log files.

## Features

- Console output for development and JSON output for production.
- Configurable file output and rotation through lumberjack.
- Request, user and trace identifiers carried through `context.Context`.
- Gin request/response logging with configurable JSON body masking.
- GORM query logging with slow-query detection.
- Configurable timestamp timezone; the default is `Asia/Ho_Chi_Minh`.

## Installation

Requires Go **1.22+**, as specified in [go.mod](go.mod).

```sh
go get github.com/thienel/tlog
```

## Quick start

```go
package main

import (
    "context"

    "github.com/thienel/tlog"
    "go.uber.org/zap"
)

func main() {
    cfg := tlog.DefaultConfig().
        WithEnvironment("production").
        WithAppName("example-api").
        WithLevel("info")

    if err := tlog.Init(cfg); err != nil {
        panic(err)
    }
    defer tlog.Sync()

    ctx := tlog.WithRequestID(context.Background(), "request-123")
    tlog.InfoCtx(ctx, "Application started", zap.Int("port", 8080))
}
```

## Integrations

Use `tlog.GinMiddleware(...)` for a Gin router and `tlog.NewGormLogger(...)` as the logger in a GORM configuration. Options control skipped paths, request IDs, body capture, masking and slow-query thresholds.

The [configuration and integration guide](docs/GUIDE.md) contains the full option reference, context helpers, Gin and GORM examples, file rotation and timezone configuration.

Body masking applies to configured JSON fields. Query strings, SQL and non-JSON payloads need their own data-handling policy; review logging options before enabling body capture for sensitive traffic.

## Source map

| File | Responsibility |
| --- | --- |
| [config.go](config.go) | Defaults, validation and configuration helpers |
| [logger.go](logger.go) | Logger initialization, output and global helpers |
| [context.go](context.go) | Context fields and contextual logging |
| [gin.go](gin.go) | HTTP middleware and body masking |
| [gorm.go](gorm.go) | GORM logging adapter |

## Development

```sh
go build ./...
go vet ./...
```

The repository currently has no committed test files. Database adapter examples additionally need an application-selected GORM driver.

## License

[MIT](LICENSE).
