## Odoo Deployment Summary
Deployment Odoo terdiri dari 3 komponen:
1. Nginx: SSL Termination & Reverse Proxy Server
2. Odoo: Application Server
3. Postgresql: Database Server
4. Certbot: Certificate Manager for Let's Encrypt Free SSL (Optional)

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

2. Letakkan file pada langkah nomor 1 ke dalam folder yang diinginkan sebagai working directory, misalnya: `/home/ubuntu/kororo`
3. Masuk ke dalam working directory: `~$ cd /home/ubuntu/kororo`
4. Update ownership folder data odoo: `~/kororo$ sudo chown -R 101.101 data/odoo`
5. Update file docker-compose.yml sesuai kebutuhan.<br>
Environment variables:
> * POSTGRES_PASSWORD