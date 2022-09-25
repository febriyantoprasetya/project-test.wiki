## Cron Job
Repetitive task such as renewal of let's encrypt ssl certificate and odoo data backup can be done automatically on a scheduled basis with crontab as follows
```
0 0 * * *	/usr/bin/docker exec nginx certbot renew --quiet
0 1 * * *	/usr/bin/bash ./kororo/scripts/backup.sh http://10.0.46.46:8069 kororo
```