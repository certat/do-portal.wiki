# import data

Using an exisitng dump `contactdb.pgdump` from a fody instace

```
psql <database>
create schema fody;
\i contactdb.pgdump
grant select on all tables in schema fody to do_portal ;
grant select on all sequences in schema fody to do_portal ;
grant usage on schema fody to do_portal;
```

To show tables etc of both schemas by default use:
```
set search_path to "$user", public, fody;
```

# data structure

 * create m:n relation to table `fody.organisation_automatic `
 * make the `ripe_handle` unique in the intersection table: one do-organization may have many `ripe_handle`s
 * one `ripe_handle` may only be associated with one do-organization

# API

[Fody-API-Endpoints](Fody-API-Endpoints)