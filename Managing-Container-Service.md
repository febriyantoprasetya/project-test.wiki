## Table of Contents
* [Check Container Service Status](#check-container-service-status)
* [View Logs](#view-logs)
* [Stop Single Service](#stop-single-service)
* [Start Single Service](#start-single-service)
* [Stop All Services at Once](#stop-all-services-at-service)
* [Start All Services at Once](#start-all-services-at-service)

***

## Check Container Service Status
You can check container service status using this command

```
ubuntu@ip-10-0-46-46:~/kororo$ docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED        STATUS        PORTS    `                                                                  NAMES
abed5a5be4c1   kororo-nginx           "/docker-entrypoint.…"   46 hours ago   Up 46 hours   0.0.0.0:80->80/tcp, :::80->80/tcp, 0.0.0.0:443->443/tcp, :::443->443/tcp   nginx
fb430fa4036f   kororo-odoo            "/entrypoint.sh odoo"    46 hours ago   Up 46 hours   10.0.46.46:8069->8069/tcp, 8071-8072/tcp                                   odoo
77b7464e783b   amir20/dozzle:latest   "/dozzle"                46 hours ago   Up 46 hours   10.0.46.46:8080->8080/tcp                                                  dozzle
a06941b1e6df   kororo-postgresql      "docker-entrypoint.s…"   10 days ago    Up 46 hours   10.0.46.46:5432->5432/tcp                                                  postgresql
```

## View Logs
* [Via Web UI](https://central.kororo.network/logs)
* Via CLI
`ubuntu@ip-10-0-46-46:~/kororo$ docker logs --tail 10 -f _service-name_`
example
```
ubuntu@ip-10-0-46-46:~/kororo$ docker logs --tail 10 -f odoo
2022-09-25 08:11:24,788 1 INFO kororo odoo.sql_db: ConnectionPool(used=0/count=0/max=64): Closed 1 connections
2022-09-25 08:11:24,792 26 INFO kororo odoo.service.server: Worker WorkerHTTP (26) alive
2022-09-25 08:11:24,796 28 INFO kororo odoo.service.server: Worker WorkerHTTP (28) alive
2022-09-25 08:11:24,806 31 INFO kororo odoo.service.server: Worker WorkerCron (31) alive
2022-09-25 08:11:25,427 30 INFO ? odoo: Odoo version 15.0-20220915
2022-09-25 08:11:25,427 30 INFO ? odoo: Using configuration file at /etc/odoo/odoo.conf
2022-09-25 08:11:25,427 30 INFO ? odoo: addons paths: ['/usr/lib/python3/dist-packages/odoo/addons', '/var/lib/odoo/addons/15.0', '/mnt/custom-addons']
2022-09-25 08:11:25,427 30 INFO ? odoo: database: odoo@10.0.46.46:5432
2022-09-25 08:11:25,571 30 INFO ? odoo.addons.base.models.ir_actions_report: Will use the Wkhtmltopdf binary at /usr/local/bin/wkhtmltopdf
2022-09-25 08:11:25,786 30 INFO ? odoo.service.server: Evented Service (longpolling) running on 0.0.0.0:8072
```

## Stop Single Service
You can stop specific services with the command
`docker compose stop _service-name_`
```
ubuntu@ip-10-0-46-46:~/kororo$ docker compose stop odoo
[+] Running 1/1
 ⠿ Container odoo  Stopped                                                                                                                                                                               0.2s
```

## Start Single Service
You can start specific services with the command
`docker compose start _service-name_`
```
ubuntu@ip-10-0-46-46:~/kororo$ docker compose start odoo
[+] Running 1/1
 ⠿ Container odoo  Started                                                                                                                                                                               0.5s
```

## Stop All Services at Once
```
~/kororo$ docker compose down
[+] Running 4/4
 ⠿ Container dozzle      Removed                                                                                                                                                                           2.2s
 ⠿ Container nginx       Removed                                                                                                                                                                          10.4s
 ⠿ Container odoo        Removed                                                                                                                                                                           1.5s
 ⠿ Container postgresql  Removed                                                                                                                                                                           0.3s
```

## Start All Services at Once
```
~/kororo$ docker compose up -d
[+] Running 4/4
 ⠿ Container dozzle      Started                                                                                                                                                                           1.0s
 ⠿ Container postgresql  Started                                                                                                                                                                           1.0s
 ⠿ Container odoo        Started                                                                                                                                                                           1.4s
 ⠿ Container nginx       Started                                                                                                                                                                           1.9s
```