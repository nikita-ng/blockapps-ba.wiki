# Issue: ND-8_BadGatewayError
## Description: 
On starting the strato node after restarting the system, the docker containers used in strato node was not communicating in the proper way and and giving the error 502 Bad Gateway error and 500 Internal error.

### Command1 :
docker logs strato_bloch_1

### Output1 :
`Environment variables:`
`pguser = postgres`
`pgpasswd = api`
`pghost = postgres`
`stratoHost = nginx`
`stratourl = http://nginx/strato-api/eth/v1.2`
`cirrusurl = nginx/cirrus`
`Generating locales (this might take a while)...`
`en_US.UTF-8... done`
`Generation complete.`

`BLOC`

`blockapps-bloc: libpq: failed (FATAL: password authentication failed for user "postgres"`
`FATAL: password authentication failed for user "postgres"`
`)`
`Environment variables:`
`pguser = postgres`
`pgpasswd = api`
`pghost = postgres`
`stratoHost = nginx`
`stratourl = http://nginx/strato-api/eth/v1.2`
`cirrusurl = nginx/cirrus`
`Generating locales (this might take a while)...`
`en_US.UTF-8... done`
`Generation complete.`

`BLOC`

`blockapps-bloc: libpq: failed (FATAL: password authentication failed for user "postgres"`
`FATAL: password authentication failed for user "postgres"`
`)`
`Environment variables:`
`pguser = postgres`
`pgpasswd = api`
`pghost = postgres`
`stratoHost = nginx`
`stratourl = http://nginx/strato-api/eth/v1.2`
`cirrusurl = nginx/cirrus`
`Generating locales (this might take a while)...`
`en_US.UTF-8... done`
`Generation complete.`

`BLOC`

`Using Strato URL: http://nginx/strato-api/eth/v1.2`
`Using Cirrus URL: http://nginx/cirrus`
`172.18.0.14 - - [17/Nov/2017:16:48:39 +0000] "GET /bloc/v2.2/users/ HTTP/1.0" 200 - "" "curl/7.38.0"`
`172.18.0.14 - - [17/Nov/2017:16:49:08 +0000] "POST /bloc/v2.2/users/Admin_6673_82595 HTTP/1.0" 200 - "" "axios/0.12.0"`
`[Error] [BlockApps.Bloc22.Monad:321] [2017-11-17T16:49:09] StratoError (FailureResponse {responseStatus = Status`
`{statusCode = 502, statusMessage = "Bad Gateway"}`

`, responseContentType = text/html, responseBody = "<html>\r\n<head><title>502 Bad Gateway</title></head>\r\n<body bgcolor=\"white\">\r\n<center><h1>502 Bad Gateway</h1></center>\r\n<hr><center>nginx/1.10.3 (Ubuntu)</center>\r\n</body>\r\n</html>\r\n"})`
`CallStack:`
`blocError, called at BlockApps.Bloc22.Monad:321:11`
`blocStrato, called at BlockApps.Bloc22.Server.Users:75:11`
`172.18.0.14 - - [17/Nov/2017:16:49:10 +0000] "POST /bloc/v2.2/users/Admin_6673_82595/a7a2e7181211f4cafa91f162a1c4974a2ba44b37/fill HTTP/1.0" 500 - "" "axios/0.12.0"`
`172.18.0.14 - - [17/Nov/2017:16:50:38 +0000] "POST /bloc/v2.2/contracts/compile HTTP/1.0" 200 - "" "axios/0.12.0"`

### Command2 :
docker logs strato_nginx_1

### Output2 :
`+ set -e`
`+ MIN_TIMEOUT=60`
`+ authBasic='{authBasic:-true}'`
`+ blockTime=13`
`+ '[' -z '' ']'`
`+ echo 'Using the default password for user "admin"'`
`Using the default password for user "admin"`
`++ false`
`++ echo no`
`+ ln -sf nginx-nossl.conf /etc/nginx/nginx.conf`
`+ BLOC_TIMEOUT=65`
`+ '[' 65 -lt 60 ']'`
`+ sed -i 's/<BLOC_TIMEOUT>/65/g' /etc/nginx/nginx.conf`
`+ '[' '{authBasic:-true}' '!=' true ']'`
`+ sed -i /auth_basic/d /etc/nginx/nginx.conf`
`+ service nginx start`
 `* Starting nginx nginx`
`+ tail -n0 -F /var/log/nginx/access.log /var/log/nginx/error.log`
   `...done.`
`==> /var/log/nginx/access.log <==`

`==> /var/log/nginx/error.log <==`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:12 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:12 [error] 30#30: *1 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:13 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:13 [error] 30#30: *3 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:14 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:14 [error] 30#30: *5 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:15 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:15 [error] 30#30: *7 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:16 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:16 [error] 30#30: *9 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:17 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:17 [error] 30#30: *11 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:18 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:18 [error] 30#30: *13 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:19 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:19 [error] 30#30: *15 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:20 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:20 [error] 30#30: *17 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:21 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:21 [error] 30#30: *19 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:22 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:22 [error] 30#30: *21 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:23 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:23 [error] 30#30: *23 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:24 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:24 [error] 30#30: *25 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:26 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:26 [error] 30#30: *27 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:28 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:28 [error] 30#30: *29 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:29 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:29 [error] 30#30: *31 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:31 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:31 [error] 30#30: *33 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:32 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:32 [error] 30#30: *35 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:33 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:33 [error] 30#30: *37 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:34 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:34 [error] 30#30: *39 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:35 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:35 [error] 30#30: *41 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:36 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:36 [error] 30#30: *43 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:37 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:37 [error] 30#30: *45 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:38 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:38 [error] 30#30: *47 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /bloc/v2.2/users/ HTTP/1.1", upstream: "http://172.18.0.10:8000/bloc/v2.2/users/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:39 +0000] "GET /bloc/v2.2/users/ HTTP/1.1" 200 12 "-" "curl/7.38.0" "-"`
`172.18.0.13 - - [17/Nov/2017:16:48:39 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:39 [error] 30#30: *51 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:40 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:40 [error] 30#30: *53 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:41 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:41 [error] 30#30: *55 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:42 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:42 [error] 30#30: *57 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:43 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:43 [error] 30#30: *59 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:44 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:44 [error] 30#30: *61 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:45 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:45 [error] 30#30: *63 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:46 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:46 [error] 30#30: *65 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:47 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:47 [error] 30#30: *67 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:48 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:48 [error] 30#30: *69 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:49 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:49 [error] 30#30: *71 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:50 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:50 [error] 30#30: *73 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:51 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:51 [error] 30#30: *75 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:52 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:52 [error] 30#30: *77 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:53 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:53 [error] 30#30: *79 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:54 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:54 [error] 30#30: *81 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:55 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:55 [error] 30#30: *83 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:56 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:56 [error] 30#30: *85 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:57 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:57 [error] 30#30: *87 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:58 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:58 [error] 30#30: *89 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:48:59 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:48:59 [error] 30#30: *91 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:00 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:00 [error] 30#30: *93 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:01 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:01 [error] 30#30: *95 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:02 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:02 [error] 30#30: *97 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:03 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:03 [error] 30#30: *99 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:05 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:05 [error] 30#30: *101 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:06 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:06 [error] 30#30: *103 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:07 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:07 [error] 30#30: *105 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:08 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:08 [error] 30#30: *109 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.1 - - [17/Nov/2017:16:49:09 +0000] "POST /bloc/v2.2/users/Admin_6673_82595 HTTP/1.1" 200 53 "-" "axios/0.12.0" "-"`
`172.18.0.10 - - [17/Nov/2017:16:49:09 +0000] "POST /strato-api/eth/v1.2/faucet HTTP/1.1" 502 182 "-" "-" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:09 [error] 30#30: *113 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.10, server: , request: "POST /strato-api/eth/v1.2/faucet HTTP/1.1", upstream: "http://172.18.0.9:3000/eth/v1.2/faucet", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.1 - - [17/Nov/2017:16:49:10 +0000] "POST /bloc/v2.2/users/Admin_6673_82595/a7a2e7181211f4cafa91f162a1c4974a2ba44b37/fill?resolve=true HTTP/1.1" 500 236 "-" "axios/0.12.0" "-"`
`172.18.0.13 - - [17/Nov/2017:16:49:10 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:10 [error] 30#30: *115 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:11 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:11 [error] 30#30: *117 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:12 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:12 [error] 30#30: *119 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:13 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:13 [error] 30#30: *121 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:14 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:14 [error] 30#30: *123 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:15 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:15 [error] 30#30: *125 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:16 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:16 [error] 30#30: *127 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:17 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:17 [error] 30#30: *129 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:18 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:18 [error] 30#30: *131 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:19 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:19 [error] 30#30: *133 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:20 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:20 [error] 30#30: *135 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:22 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:22 [error] 30#30: *137 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:23 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:23 [error] 30#30: *139 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:24 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:24 [error] 30#30: *141 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:25 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:25 [error] 30#30: *143 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:26 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:26 [error] 30#30: *145 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:30 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:30 [error] 30#30: *147 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:31 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:31 [error] 30#30: *149 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:35 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:35 [error] 30#30: *151 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:42 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:42 [error] 30#30: *153 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:50 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:50 [error] 30#30: *155 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:53 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:53 [error] 30#30: *157 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:58 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:58 [error] 30#30: *159 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:49:59 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:49:59 [error] 30#30: *161 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:00 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:00 [error] 30#30: *163 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:01 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:01 [error] 30#30: *165 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:02 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:02 [error] 30#30: *167 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:03 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:03 [error] 30#30: *169 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:04 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:04 [error] 30#30: *171 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:06 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:06 [error] 30#30: *173 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:07 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:07 [error] 30#30: *175 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:08 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:08 [error] 30#30: *177 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:10 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:10 [error] 30#30: *179 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:11 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:11 [error] 30#30: *181 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:12 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:12 [error] 30#30: *183 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:13 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:13 [error] 30#30: *185 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:14 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:14 [error] 30#30: *187 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:15 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:15 [error] 30#30: *189 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:17 +0000] "GET /cirrus/contract/ HTTP/1.1" 502 182 "-" "curl/7.38.0" "-"`

`==> /var/log/nginx/error.log <==`
`2017/11/17 16:50:17 [error] 30#30: *191 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.13, server: , request: "GET /cirrus/contract/ HTTP/1.1", upstream: "http://172.18.0.11:3333/", host: "nginx"`

`==> /var/log/nginx/access.log <==`
`172.18.0.13 - - [17/Nov/2017:16:50:18 +0000] "GET /cirrus/contract/ HTTP/1.1" 200 13 "-" "curl/7.38.0" "-"`
`172.18.0.10 - - [17/Nov/2017:16:50:38 +0000] "POST /cirrus/contract/ HTTP/1.1" 200 1440 "-" "-" "-"`
`172.18.0.13 - - [17/Nov/2017:16:50:38 +0000] "POST /bloc/v2.2/contracts/compile HTTP/1.1" 200 224 "-" "axios/0.12.0" "-"`