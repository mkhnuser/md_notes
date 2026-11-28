# Postgres Extensions

## Overview

In Postgres, extensions are enabled on a per-database basis.

## How does one check available extensions?

Use the following command to see available extensions:

    SELECT * FROM pg_available_extensions;

In the output, `installed_version` specifies the version of an extension,
if it has been enabled for a particular database.
If `installed_version` is `NULL`, then an extension is not enabled.

See "Just Use Postgres", 7.2.1 Exploring available extensions.

## How does one see enabled extensions?

    SELECT extname, extversion FROM pg_extension;

See "Just Use Postgres", 7.2.2 Installing and using extensions.

## Performance-related extensions

`pg_stat_statements`, `auto_explain`, `hypopg`.

See "Just Use Postgres", 7.3 Essential extensions for developers.
