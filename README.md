# gotemplate

[![CI](https://github.com/daulet140/gotemplate/actions/workflows/ci.yml/badge.svg)](https://github.com/daulet140/gotemplate/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Go Report Card](https://goreportcard.com/badge/github.com/daulet140/gotemplate)](https://goreportcard.com/report/github.com/daulet140/gotemplate)

A CLI that scaffolds a production-style **Go REST service** in one command, so a new microservice
starts with the same layered layout, logging, config and DB access as the rest of the fleet.

## Install

```shell
go install github.com/daulet140/gotemplate/cmd/gotemplate@latest
```

## Usage

```shell
# New service with PostgreSQL and JWT auth client
gotemplate -name orders -db postgres -auth true

# Without a database or auth
gotemplate -name notifier

# Generate model + repository + manager + HTTP handler from a JSON sample
gotemplate -struct ./order.json
```

| Flag | Description |
|------|-------------|
| `-name` | Project (module) name, a directory with this name is created |
| `-db` | `postgres`, `mysql`, `sqlite3`, `mssql` or `-` for none |
| `-auth` | `true` adds an auth-service HTTP client, login/refresh endpoints and token middleware |
| `-struct` | Path to a JSON sample: generates a typed struct and CRUD layers for it |

## What you get

```
orders/
├── cmd/main.go                  # wiring: config, zap logger, DB, HTTP server
├── config/
│   ├── config.go                # typed config
│   └── default.conf.json
├── go.mod
└── internal/
    ├── clients/http/            # outbound HTTP clients (auth service)
    ├── database/                # sqlx repositories
    ├── http/
    │   ├── server.go            # gin router, CORS, zap request logging, swagger
    │   ├── middleware/          # auth middleware
    │   ├── validator/           # request validation (go-playground/validator)
    │   └── v1/                  # versioned handlers
    ├── manager/v1/              # business logic layer
    └── models/                  # DB, request and response models
```

Stack of the generated service: **gin**, **sqlx**, **zap**, **go-playground/validator**, **swaggo** (OpenAPI docs),
**testify** + **go-sqlmock** for tests.

The layers are separated (handler → manager → repository) so each one can be unit-tested with mocks.
