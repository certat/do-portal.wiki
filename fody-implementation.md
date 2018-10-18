# import data

`psql <database>`
`> create schema fody;`

`$ psql <database> < contactdb.pgdump`

# data structure

create m:n relation to table fody.organisation_automatic
make the ripe_handle unique ie on org may have many ripe_handles
one ripe_handle may only be associated with one org



