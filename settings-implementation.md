For each displayed net-object in the organization view there is a
settings option with following fields:
* delivery protocol [dropdown]: `Mail`, `REST API`, `AMQP`
* delivery format [dropdown]: `CSV`, `JSON`
* notification interval [integer field (in seconds)]. - [Exceptions are realized by input of value 0]

This settings should be effective in IntelMQ. The mechanism should be realized by a RESTful API. It should be possible to query all settings at once but also to query for settings for a defined do-orga and/or defined net-object.

`curl 'http://127.0.0.1:8000/cp/1.0/settings_tbd/<asn>'`
`curl 'http://127.0.0.1:8000/cp/1.0/settings_tbd/<cidr>'`

returns settings + abusec + org_id 