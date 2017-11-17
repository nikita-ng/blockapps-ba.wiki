
# Command: docker logs strato_bloch_1
# Output:
Environment variables:
pguser = postgres
pgpasswd = api
pghost = postgres
stratoHost = nginx
stratourl = http://nginx/strato-api/eth/v1.2
cirrusurl = nginx/cirrus
Generating locales (this might take a while)...
en_US.UTF-8... done
Generation complete.
██████╗ ██╗ ██████╗ ██████╗
██╔══██╗██║ ██╔═══██╗██╔════╝
██████╔╝██║ ██║ ██║██║
██╔══██╗██║ ██║ ██║██║
██████╔╝███████╗╚██████╔╝╚██████╗
╚═════╝ ╚══════╝ ╚═════╝ ╚═════╝

blockapps-bloc: libpq: failed (FATAL: password authentication failed for user "postgres"
FATAL: password authentication failed for user "postgres"
)
Environment variables:
pguser = postgres
pgpasswd = api
pghost = postgres
stratoHost = nginx
stratourl = http://nginx/strato-api/eth/v1.2
cirrusurl = nginx/cirrus
Generating locales (this might take a while)...
en_US.UTF-8... done
Generation complete.
██████╗ ██╗ ██████╗ ██████╗
██╔══██╗██║ ██╔═══██╗██╔════╝
██████╔╝██║ ██║ ██║██║
██╔══██╗██║ ██║ ██║██║
██████╔╝███████╗╚██████╔╝╚██████╗
╚═════╝ ╚══════╝ ╚═════╝ ╚═════╝

blockapps-bloc: libpq: failed (FATAL: password authentication failed for user "postgres"
FATAL: password authentication failed for user "postgres"
)
Environment variables:
pguser = postgres
pgpasswd = api
pghost = postgres
stratoHost = nginx
stratourl = http://nginx/strato-api/eth/v1.2
cirrusurl = nginx/cirrus
Generating locales (this might take a while)...
en_US.UTF-8... done
Generation complete.
██████╗ ██╗ ██████╗ ██████╗
██╔══██╗██║ ██╔═══██╗██╔════╝
██████╔╝██║ ██║ ██║██║
██╔══██╗██║ ██║ ██║██║
██████╔╝███████╗╚██████╔╝╚██████╗
╚═════╝ ╚══════╝ ╚═════╝ ╚═════╝

Using Strato URL: http://nginx/strato-api/eth/v1.2
Using Cirrus URL: http://nginx/cirrus
172.18.0.14 - - [17/Nov/2017:16:48:39 +0000] "GET /bloc/v2.2/users/ HTTP/1.0" 200 - "" "curl/7.38.0"
172.18.0.14 - - [17/Nov/2017:16:49:08 +0000] "POST /bloc/v2.2/users/Admin_6673_82595 HTTP/1.0" 200 - "" "axios/0.12.0"
[Error] [BlockApps.Bloc22.Monad:321] [2017-11-17T16:49:09] StratoError (FailureResponse {responseStatus = Status
{statusCode = 502, statusMessage = "Bad Gateway"}

, responseContentType = text/html, responseBody = "<html>\r\n<head><title>502 Bad Gateway</title></head>\r\n<body bgcolor=\"white\">\r\n<center><h1>502 Bad Gateway</h1></center>\r\n<hr><center>nginx/1.10.3 (Ubuntu)</center>\r\n</body>\r\n</html>\r\n"})
CallStack:
blocError, called at BlockApps.Bloc22.Monad:321:11
blocStrato, called at BlockApps.Bloc22.Server.Users:75:11
172.18.0.14 - - [17/Nov/2017:16:49:10 +0000] "POST /bloc/v2.2/users/Admin_6673_82595/a7a2e7181211f4cafa91f162a1c4974a2ba44b37/fill HTTP/1.0" 500 - "" "axios/0.12.0"
172.18.0.14 - - [17/Nov/2017:16:50:38 +0000] "POST /bloc/v2.2/contracts/compile HTTP/1.0" 200 - "" "axios/0.12.0"
