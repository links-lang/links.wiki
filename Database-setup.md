To run Links programs that manipulate the database you need to install one of the following database engines on your system: MySQL, PostgreSQL, or SQLite3. Once you have done that you need to compile Links with at least one of these database backends enabled.

The following instructions assume you are installing PostgreSQL, but 

1. Install the `postgresql` package (or `mysql` or `sqlite3` as required) using your package manager, e.g. on Debian or Ubuntu this will be something like:

   ```
   apt-get install postgresql
   ```

   Once you've done that you need to configure the database by creating a new user and creating at least one database for that user. If you want to [run the Links test suite](https://github.com/links-lang/links/wiki/Running-the-test-suite) you should create a database called `links`. Refer to [PostgreSQL documentation](https://www.postgresql.org/docs/manuals/) or the respective documentation for other databases for instructions how to manage users and databases.

2. Install OCaml bindings for PostgreSQL (or other databases). This can be done using OPAM:

   ```
   opam install postgresql
   ```

   Note that these bindings require some extra development libraries installed on your system. OPAM will guide you in case these are missing.

3. The Links Makefile automatically detects whether the postgresql (or other database) package is installed, and if so compiles in support for the corresponding database driver(s).  If you have already installed Links by building from source, you will need to re-build and re-install it.  If you have installed Links using OPAM, installing the `postgresql` (or other) OPAM module should automatically trigger recompilation of Links.  If this does not happen, you can force Links to be reinstalled using `opam reinstall links`, or, if all else fails, `opam remove links` followed by `opam install links`.
