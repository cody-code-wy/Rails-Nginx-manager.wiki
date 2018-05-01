# Models

## Server

#### Has 0 or 1 SSL Config

#### Has Many Locations

__listen:string__
Is the value for the listen directive of nginx directly

__domain:string__
Is the value for the server_name directive of nginx directly

__logging:boolean__
Sets if an access_log directive should be generated or not
if true the access log will be generated as
`access_log /var/log/nginx/$server_name.access.log`

## SSL Configs

#### References Server

__certificate:string__
Is the location of the .crt file for the ssl certificate

__key:string__
Is the location of the .key file for the ssl certificate

----

All other settings are currently auto generated without any user config as
```
ssl on;
ssl_session_cache builtin:1000 shared:ssl:10m;
ssl_protocols TLSv1 TLSV1.1 TLSv1.2;
ssl_ciphers HIGH:!eNULL:!EXPORT:!CAMELLIA:!DEL:!MD5:!PSX:!RC4;
ssl_perfer_server_ciphers on;
```

## Locations

#### References Server

__modifier:int__
enum maps as
```
0=none
1='='
2='~'
3='~*'
4='^~'
```

__path:string__
is the path parameter for location eg: `/`

__type:int__
enum maps as
```
0=Static Host
1=Reverse Proxy
2=FastCGI Proxy
```

__pass:string__
behavior is different depending on the type
- for Static Host in the value of the root directive of the location block
- for reverse proxy is the value of the proxy_pass directive of the location block
- for FastGCI proxy is the value of the fastgci_pass directive of the location block

----

for all reverse proxy servers these lines will also be included in the location block
```
proxy_set_header Host $host;
proxy_set_header X-Real_IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_read_timeout 90;
```

