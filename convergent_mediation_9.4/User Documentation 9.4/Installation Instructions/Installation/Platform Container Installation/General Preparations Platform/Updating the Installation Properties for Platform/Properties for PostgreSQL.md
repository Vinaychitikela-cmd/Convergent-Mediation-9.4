You need to set the following properties in `install.xml` for a PostgreSQL database: 

**Property**

**Description**

_install.pg.admin_

Default value: `postgres`

This property specifies the PostgreSQL administrator username.

_install.pg.admin.password_

Default value: `postgres`

This property specifies the PostgreSQL administrator password.

_install.pg.owner_

Default value: `mzowner`

This property specifies the PostgreSQL username for the database owner. This user will own all the data definitions in the PostgreSQL instance to be created.

This property is also used for the database schema.

note

**Note!**

The installation fails if the same username is configured for both the database owner, `install.pg.owner`, and the `mz.jdbc.user`_._

**Note!**

The installation fails if the same username is configured for both the database owner, `install.pg.owner`, and the `mz.jdbc.user`_._

_install.pg.password_

Default value: `mz`

This property specifies the password for the database owner, defined with the `install.pg.owner` variable described above.

_install.pg.db.name_

Default value: `mz`

This property specifies the name of the PostgreSQL database name.

note

**Note!**

The name has to be stated in lower case since PostgreSQL does not support names in upper case.

**Note!**

The name has to be stated in lower case since PostgreSQL does not support names in upper case.

_install.pg.host_

Default value: `127.0.0.1`

This property specifies IP address or hostname of the database instance.

_install.pg.port_

Default value: `5432`

This property specifies the PostgreSQL database port.

_install.pg.tb.space.tab_

Default value: `pg_default`

This property specifies the name of the tablespace to use to create the table in.

_install.pg.tb.space.tab.location_

Default value: `/data/dbs`

This property specifies the directory location of the tablespace. This is only applicable for tablespace where `install.pg.tb.space.tab` is not set to `pg_default`.

note

**Note!**

The directory must exist, be empty, and be owned by the PostgreSQL system user.

The directory must be different from the one configured in `install.pg.tb.space.idx.location`.

**Note!**

The directory must exist, be empty, and be owned by the PostgreSQL system user.

The directory must be different from the one configured in `install.pg.tb.space.idx.location`.

_install.pg.tb.space.idx_

Default value: `pg_default`

This property specifies the name of the tablespace to use for the index.

_install.pg.tb.space.idx.location_

Default value: `/data/dbs`

This property specifies the directory location of the tablespace. This is only applicable for tablespace where `install.pg.tb.space.idx` is not set to `pg_default`.

note

**Note!**

The directory must exist, be empty, and be owned by the PostgreSQL system user.

The directory must be different from the one configured in `install.pg.tb.space.tab.location`.

**Note!**

The directory must exist, be empty, and be owned by the PostgreSQL system user.

The directory must be different from the one configured in `install.pg.tb.space.tab.location`.