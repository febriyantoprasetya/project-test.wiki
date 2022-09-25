## Odoo Deployment Summary
Deployment Odoo terdiri dari 3 komponen:
1. Nginx: SSL Termination & Reverse Proxy Server
2. Odoo: Application Server
3. Postgresql: Database Server
4. Certbot: Certificate Manager for Let's Encrypt Free SSL (Optional)
5. Dozzle: Web Based Docker Container Log Viewer (Optional)

## Requirements
### Software
1. Linux Server
2. Docker Engine & Compose
### Ports
Pastikan port berikut dapat diakses oleh pengguna
1. 80
2. 443

## Deployment Step
### Summary
Odoo dapat dideploy dengan beberapa cara seperti menggunakan packaged installer, dari source dan dalam mode kontainer. Pada deployment ini kita menggunakan mode kontainer menggunakan docker compose.
Link deployment resmi: [Odoo 15.0 Documentation Official](https://www.odoo.com/documentation/15.0/administration/install/install.html#)

### Install Docker Engine
Instalasi docker engine berbeda pada tiap OS, pada deployment ini kita menggunakan Ubuntu Server OS.
Instalasi dapat dilakukan dengan mengikuti instruksi dari dokumentasi resmi Docker [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

### Deploy Odoo
1. Download file yang diperlukan untuk deploy Odoo Kororo. [Google Drive](#)
<br>Struktur file & folder:
> - **kororo**
>   - docker-compose.yml
>   - apps
>     - nginx
>       - 40-certbot.sh
>       - Dockerfile
>       - conf.d
>         - odoo.conf
>       - letsencrypt
>       - ssl
>     - odoo
>       - Dockerfile
>       - addons15_kororo
>       - conf
>         - odoo.conf
>     - postgresql
>         - Dockerfile
>         - init-user-db.sh
>         - pg_hba.conf
>         - postgresql.conf
>   - data
>     - odoo
>       - addons
>       - filestore
>       - sessions
>     - postgresql

2. Letakkan file pada langkah nomor 1 ke dalam folder yang diinginkan sebagai working directory, misalnya: `/home/ubuntu/`
3. Masuk ke dalam working directory: `~$ cd /home/ubuntu/kororo`
4. Update ownership folder data odoo: `~/kororo$ sudo chown -R 101.101 data/odoo`
5. Update file _docker-compose.yml_ sesuai kebutuhan.<br>
Environment variables berikut akan digunakan oleh postgresql untuk inisialisasi database:
> * _POSTGRES_USER_ username untuk super user postgresql
> * _POSTGRES_PASSWORD_ password untuk super user postgresql
> * _INIT_ODOO_DB_USER_ username untuk odoo database
> * _INIT_ODOO_DB_NAME_ password untuk odoo database
> * _INIT_ODOO_DB_PASSWORD_ nama database untuk odoo database
6. Update file `apps/odoo/conf/odoo.conf` sesuai kebutuhan.<br>
> * _admin_passwd_ master password odoo, digunakan untuk mengelola database odoo seperti create/delete/backup/restore.
> * _db_host_ host postgresql server
> * _db_user_ username postgresql untuk odoo
> * _db_password_ password postgresql untuk odoo
> * _db_name_ nama database postgresql untuk odoo
> * _
> * _
> * _
> * _