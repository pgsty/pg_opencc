# pg_opencc

[![Release](https://img.shields.io/github/v/release/pgsty/pg_opencc)](https://github.com/pgsty/pg_opencc/releases/tag/v0.1.0)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

`pg_opencc` packages [OpenCC](https://github.com/BYVoid/OpenCC) as the SQL
extension `opencc`. Convert between Simplified and Traditional Chinese,
apply Taiwan or Hong Kong vocabulary, or convert Japanese Kanji forms.
The shared library embeds the dictionaries used for each conversion.

## Install

Use a UTF8 database. With Pigsty's package manager, run:

```sh
pig repo add pgsql -u
pig ext add opencc
```

CI tests PostgreSQL 14–18. Pigsty provides packages for PostgreSQL 15–19.
See the [download matrix](https://ext.pgsty.com/download/#opencc) for available builds.

Building from the release checkout requires PostgreSQL development headers,
CMake, Python 3, Make and a C++17 compiler:

```sh
make PG_CONFIG=pg_config && sudo make install PG_CONFIG=pg_config
```

## Convert text

A role with `CREATE` privilege on the database can install this trusted extension.

```sql
CREATE EXTENSION IF NOT EXISTS opencc;

SELECT opencc.s2twp('安装内存条');
-- 安裝記憶體模組

SELECT opencc.s2twp('海内存知己');
-- 海內存知己
```

The Taiwan phrase dictionary converts the hardware term in the first query
and preserves the word boundary in the second. Use a named config for a
fixed conversion, or call `opencc.localize` with a target locale.

Conversion functions are immutable within a release and can be used in
expression indexes or stored generated columns. Review stored dependencies
before upgrading to a release that changes the conversion dictionaries.

## Documentation

- [User guides](https://ext.pgsty.com/docs/opencc/) and [中文文档](https://ext.pgsty.com/zh/docs/opencc/)
- [Installation](https://ext.pgsty.com/docs/opencc/installation/)
- [SQL reference](https://ext.pgsty.com/docs/opencc/reference/)
- [Release notes](https://ext.pgsty.com/release/opencc/) and [changelog](CHANGELOG.md)

The [vendoring record](vendor/README.md) identifies the OpenCC distribution
used by the build.

## License

The extension uses the [Apache License 2.0](LICENSE). The bundled engine,
dictionaries and dependencies are attributed in [NOTICE](NOTICE).
