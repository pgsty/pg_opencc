# pg_opencc

[![Release](https://img.shields.io/github/v/release/pgsty/pg_opencc?display_name=tag&sort=semver)](https://github.com/pgsty/pg_opencc/releases/latest)
[![opencc documentation](https://img.shields.io/badge/Docs-opencc-slategray?style=flat)](https://ext.pgsty.com/docs/opencc/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

`pg_opencc` converts Simplified and Traditional Chinese in SQL, including regional
vocabulary for Taiwan and Hong Kong. The SQL extension `opencc` embeds OpenCC 1.4.2
and its dictionaries.

## Quick start

Install the Linux package with PIG. Set `-v` to your PostgreSQL major (15–19). [Get PIG](https://pig.pgsty.com/)

```sh
pig repo add pgsql -u
pig ext add opencc -v 19
```

In a UTF8 database, compare standard Traditional Chinese with Taiwan vocabulary.

```sql
CREATE EXTENSION opencc;

SELECT opencc.s2t('安装内存条')   AS traditional,
       opencc.s2twp('安装内存条') AS taiwan;
-- traditional | taiwan
-- 安裝內存條  | 安裝記憶體模組
```

[SQL reference](https://ext.pgsty.com/docs/opencc/reference/) · [中文文档](https://ext.pgsty.com/zh/docs/opencc/) · [OpenCC and bundled licenses](NOTICE)
