---
title: "ParquetQuickView: previewing Parquet files on a Mac"
excerpt: "A macOS Quick Look extension that previews Apache Parquet files in Finder: schema, row counts, compression and the first 200 rows."
collection: portfolio
---

**[Source on GitHub](https://github.com/simreaney/parquetQuickView)**

Apache Parquet is a compact column-based format for large tables of data, but macOS cannot preview it. ParquetQuickView adds a Quick Look extension, so that selecting a `.parquet` file in Finder and pressing Space shows:

- the schema, as column names and types;
- the number of rows, columns and row groups, and the compression codec;
- the first 200 rows as a scrollable table.

The extension reads the file with DuckDB's Parquet reader, which handles Snappy, ZSTD and Gzip compression and all Parquet types. DuckDB is bundled inside the extension, so the preview works offline and does not need anything else installed. The preview follows the system's light or dark mode.

It needs macOS 13 or later on Apple Silicon. A single install script builds the app with Xcode and registers the extension. It is a modern Quick Look preview extension, not one of the older `.qlgenerator` plugins, which no longer load on current versions of macOS.
