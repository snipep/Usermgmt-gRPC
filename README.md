# User Management gRPC Service

[![CI](https://github.com/snipep/Usermgmt-gRPC/actions/workflows/ci.yml/badge.svg)](https://github.com/snipep/Usermgmt-gRPC/actions/workflows/ci.yml)

A minimal gRPC server and client in Go with Protocol Buffers. The client sends a name and age, and the server returns the user with a generated ID.

## Run

Requires Go 1.26 or newer.

```bash
go run ./usermgmt_server     # listens on :50051
go run ./usermgmt_client     # creates two sample users
```

Use `-addr` on either program to change the address.

## Layout

| Path | Contents |
| --- | --- |
| `usermgmt/` | `.proto` definition and generated Go code |
| `usermgmt_server/` | gRPC server |
| `usermgmt_client/` | Sample client |

This is a learning project: users are not stored, and connections are not encrypted or authenticated.
