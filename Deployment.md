## Table of Content
* [Odoo Deployment Summary](#odoo-deployment-summary)
* [Requirements](#requirements)
  * [Software](#software)
  * [Ports](#ports)
* [Deployment Step](#deployment-step)
  * [Summary](#summary)
  * [Install Docker Engine](#install-docker-engine)
  * [Deploy Odoo](#deploy-odoo)
    * [Configuration Files](#configuration-files)
    * [Configuration](#configuration)
    * [Deploying](#deploying)

***

## Odoo Deployment Summary
Odoo deployment consists of 3 components
1. Nginx: SSL Termination & Reverse Proxy Server
2. Odoo: Application Server
3. Postgresql: Database Server
4. Certbot: Certificate Manager for Let's Encrypt Free SSL (Optional)
5. Dozzle: Web Based Docker Container Log Viewer (Optional)

***

## Requirements
### Software
1. Linux Server
2. Docker Engine & Compose
### Ports
Make sure the following ports are accessible to users
1. 80 (tcp/http)
2. 443 (tcp/https)

***

## Deployment Step
### Summary
Odoo deployment available in several ways such as using a packaged installer, from source and using container.

In this deployment we use container deployment using docker compose.

Official Odoo Install Documentation: [Odoo 15.0 Documentation Official](https://www.odoo.com/documentation/15.0/administration/install/install.html#)

### Install Docker Engine
Docker Engine installation can be done by following the instructions from the official Docker documentation [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

### Deploy Odoo
#### Configuration Files
1. Download required files to deploy Odoo Kororo. [Google Drive](https://drive.google.com/file/d/1h9PKH3D9mRpJOFVAggGfrmx_Xxk-tgYD/view?usp=sharing) (zip pass: `kororo_conf22`)

   File & folder structure:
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

2. Put the downloaded fiels into the desired folder as working directory, for example: `/home/ubuntu/`
3. Go to the working directory: `~$ cd /home/ubuntu/kororo`
4. Update ownership odoo data folder: `~/kororo$ sudo chown -R 101.101 data/odoo`

#### Configuration
1. Update `docker-compose.yml` file as needed.<br>
The following environment variables will be used by postgresql for database initialization:
> * _POSTGRES_USER_ username for postgresql super user
> * _POSTGRES_PASSWORD_ password for postgresql super user
> * _INIT_ODOO_DB_USER_ database username used by odoo
> * _INIT_ODOO_DB_NAME_ database password used by odoo
> * _INIT_ODOO_DB_PASSWORD_ database name used by odoo
2. Update `apps/odoo/conf/odoo.conf` file as needed.<br>
> * _admin_passwd_ master password odoo, used for managing odoo database like create/delete/backup/restore.
> * _db_host_ postgresql server host
> * _db_user_ same value as _INIT_ODOO_DB_USER_
> * _db_password_ same value as _INIT_ODOO_DB_PASSWORD_
> * _db_name_ same value as _INIT_ODOO_DB_NAME_
3. Update `apps/nginx/conf.d/odoo.conf` file as needed, for example _server_name_ & ssl certificate value.
4. (Optional) If you want to use your own SSL certificate, place it under `apps/nginx/ssl`, then:
   * update SSL parameters pada konfigurasi nginx `apps/nginx/conf.d/odoo.conf`
   * set _CERTBOT_ENABLED=false_ pada `docker-compose.yml`

#### Deploying
Make sure you are in working directory `/home/ubuntu/kororo` and execure the following command
`~/kororo$ docker compose up -d --build`