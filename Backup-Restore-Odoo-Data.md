## Table of Contents
* [Summary](#summary)
* [Backup/Restore Via Web UI](#backuprestore-via-web-ui)
* [Backup via CLI](#backup-via-cli)
* [Restore via CLI](#restore-via-cli)

## Summary
Odoo backup only includes data only (filestore & database data) and can be done via Web UI or CLI.

Usually developers do backups via the web for reproducing issue in their local, while backups via CLI can be used for automated backups using cron.

It is recommended to move the backup data out of the server, for example moving to s3 or nfs storage.


## Backup/Restore Via Web UI
Backup/Restore can be done in this page [Odoo Database Manager](https://central.kororo.network/web/database/manager)

## Backup via CLI
Backup via CLI can be done using `backup.sh` script in the `/home/ubuntu/kororo/scripts` folder.

Script usage
`backup.sh http://odoo-ip:odoo-port odoo-database-name`

```
~/kororo/scripts$ ./backup.sh http://10.0.46.46:8069 kororo
Note: Unnecessary use of -X or --request, POST is already inferred.
*   Trying 10.0.46.46:8069...
* TCP_NODELAY set
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Connected to 10.0.46.46 (10.0.46.46) port 8069 (#0)
> POST /web/database/backup HTTP/1.1
> Host: 10.0.46.46:8069
> User-Agent: curl/7.68.0
> Accept: */*
> Content-Length: 365
> Content-Type: multipart/form-data; boundary=------------------------471390ccdf66f4a2
>
} [365 bytes data]
* We are completely uploaded and fine
100   365    0     0  100   365      0    113  0:00:03  0:00:03 --:--:--   113* Mark bundle as not supporting multiuse
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
100   365    0     0  100   365      0     90  0:00:04  0:00:04 --:--:--    90< Content-Type: application/octet-stream; charset=binary
< Content-Disposition: attachment; filename*=UTF-8''kororo_2022-09-25_08-42-14.zip
< Set-Cookie: session_id=5389b7c411662e309f0662ee3dab3e4657073724; Expires=Sat, 24-Dec-2022 08:42:18 GMT; Max-Age=7776000; HttpOnly; Path=/
< Connection: close
< Server: Werkzeug/1.0.1 Python/3.9.2
< Date: Sun, 25 Sep 2022 08:42:18 GMT
<
{ [1250 bytes data]
100 3912k    0 3911k  100   365   917k     85  0:00:04  0:00:04 --:--:--  917k
* Closing connection 0
File location: /home/ubuntu/kororo/backup/kororo.2022-09-25-08-42.zip
```

## Restore via CLI
Backup via CLI can be done using `restore.sh` script in the `/home/ubuntu/kororo/scripts` folder.

Script usage
`./restore.sh -h http://odoo-ip:odoo-port -r -p _master-password_ -d _new-database-name_  -f _backup-file-path_`