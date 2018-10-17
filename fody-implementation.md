# import data

`psql <database>`
`> create schema fody;`

`$ psql <database> < contactdb.pgdump`

# data structure

create 1:n relation of ripe handles to orgranizations using an intersection table in the public namespace.
The fody namespace should not be touched.