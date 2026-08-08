# ColrowDB

**A lightweight, stateful database built in Rust.**

ColrowDB is a local-first database designed around a few simple ideas:

* **Stateful**, your database state lives with the database.
* **Offline**, no internet connection required.
* **Lightweight**, minimal dependencies and a small footprint.
* **Rust**, built from the ground up in Rust.
* **Row + column storage**, starting with rows, with columnar storage planned.
* **No SQL**, ColrowDB is not trying to be PostgreSQL.

## Status

**Very early development**

The storage engine is currently being built from the ground up. APIs, storage formats, and protocols are expected to change.

## Architecture

ColrowDB is a workspace containing the database engine, server, client library, query language, and supporting components.

```text
colrowdb/
├── crates/
│   ├── colrowdb/              # Database engine
│   ├── colrowdb-server/       # Database server
│   ├── colrowdb-client/       # Rust client (crate to easily connect to ColrowDB)
│   ├── bql/                   # Better Query Language
│   └── colrowdb-protocol/     # Wire protocol
│
└── bin/
    └── colrowdb/              # CLI / server binary
```

## BQL

ColrowDB does not use SQL.

The planned query language is **BQL - Better Query Language**, designed specifically around ColrowDB rather than attempting to reproduce SQL.

> BQL is currently experimental and subject to change.

## License

ColrowDB is licensed under the **Apache License 2.0**.

See [`LICENSE.md`](LICENSE.md) for the full license text.
