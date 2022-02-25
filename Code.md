## lgsl_protocol.php
### lgsl_query_live
That function querying a server data
```php
lgsl_query_live(query_protocol (String), ip (String), connection_port (Integer), query_port (Integer), software_port (Integer), request (Integer));
```
`query_protocol` - one of protocol which can be picked from variable [$lgsl_type_list](https://github.com/tltneon/lgsl/blob/master/lgsl_files/lgsl_protocol.php#L19) (to be sure what protocol are you needed - visit [Supported games](https://github.com/tltneon/lgsl/wiki/Supported-Games,-Query-protocols,-Default-ports) page) <br />
`ip` - ip or domain name of game server<br />
`connection_port` - server's connection port<br />
`query_port` - server query port<br />
`software_port` - server query port for softwares (for some old games, otherwise sets to 0)<br />
`request` - string which can contains: `s` - server data, `e` - extra data (settings, etc.), `p` - players data<br />

Example:
```php
lgsl_query_live('urbanterror', '176.9.28.206', 27971, 27971, 0, "sep");
```