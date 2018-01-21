Instructions to get a production installation of TM3 working with Nginx. 

Here are some helpful resources to reference:
  * https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04
  * https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04#create-a-gunicorn-systemd-service-file
  * https://www.digitalocean.com/community/tutorials/how-to-deploy-python-wsgi-apps-using-gunicorn-http-server-behind-nginx#configuring-nginx

### Install Python 3.6, Geo Libs, and NodeJS 8.*

```bash
sudo add-apt-repository ppa:jonathonf/python-3.6
sudo apt-get update
sudo apt-get install python3.6
sudo add-apt-repository ppa:imincik/gis
sudo apt-get install libproj-dev libgdal-dev python-gdal libgeos-dev
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y build-essential
sudo apt-get install npm
```

If you're still having trouble getting a NodeJS v8.* installed:

```bash
sudo npm cache clean -f
sudo npm install -g n
sudo n 8.9.1
```

Restart your machine.

### Install venv and pip

```bash
sudo apt-get install python3.6-venv
sudo apt install python-pip
```

### Clone Repo, Install Packages, and Activate

```bash
git clone https://github.com/hotosm/tasking-manager.git
cd tasking-manager
pip install --upgrade pip
pip install -r requirements.txt
python3.6 -m venv ./venv
source ./venv/bin/activate
```

### Install PostgreSQL and PostGIS

```bash
sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main"
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt update
sudo apt install postgresql-9.6 postgresql-contrib-9.6
sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt update
sudo apt install postgis postgresql-9.6-postgis-2.3
```

### Create User, Database, PostGIS Extension

```bash
sudo -u postgres psql
CREATE USER "hottm" PASSWORD 'hottm';
CREATE DATABASE "tasking-manager" OWNER "hottm";
\c "tasking-manager";
CREATE EXTENSION postgis;
\q
```

### Build Database

We're going to setup the database and try out a dev instance to make sure things are working so far...

First setup environment variables:

```bash
export TM_DB=postgresql://hottm:hottm@localhost/tasking-manager
export TM_SECRET=<pick any value>
export TM_CONSUMER_KEY=<OSM OAuth Consumer Key>
export TM_CONSUMER_SECRET=<OSM OAuth Consumer Key>
export PYTHONUNBUFFERED=1
export TM_ENV=Dev
```

### Activate and run the db script

```bash
source ./venv/bin/activate
python3.6 manage.py db upgrade
Build Client AngularJS Project
cd client
sudo ln -s "$(which nodejs)" /usr/bin/node
sudo npm install -g gulp
npm install
gulp build
cd ..
```

### Run Dev Server

Find out if everything is working so far!

```bash
python3.6 manage.py runserver -d -r
```

### Run gunicorn
Now try out running the server via gunicorn. This should be installed already in your venv via the project's requirements.txt.

```bash
gunicorn manage:application
```

And a more fancy setup, inspired by the Docker file...

```bash
gunicorn -b 0.0.0.0:8000 -w 7 --timeout 179 manage:application
```

### Run it as a UNIX file socket

We want to bind with NGINX with a unix file socket, rather than using the TCP/IP stack. Let's turn it on so we can work on NGINX. 

Note that -w 7 means that we have 7 workers. This could be calculated by: ((cores x 2) + 1))

```bash
gunicorn -b unix:tm3.sock -w 7 --timeout 179 manage:application
```

### Install NGINX

```bash
sudo apt-get install nginx
```

### Create tm3 config in sites-available

```bash
vim /etc/nginx/sites-available/tm3
```

```bash
server {
    listen 80;
    location / {
     root /home/tm3 <replace_user_here>/tasking-manager/server/web/static/dist;
     try_files $uri $uri/ @api;
     expires max;
        client_max_body_size 200M;
     access_log off;
 }
 location @api {
     include proxy_params;
     proxy_pass http://unix:/home/tm3 <replace_user_here>/tasking-manager/tm3.sock;
 }
}
```

Replace the paths to wherever the static assets as well as socket file are on your file system.

This is a setup that has NGINX serve the static assets and only talk to gunicorn for API calls. A more simple, but less performant setup would be:

```bash
server {
    listen 80;
    location / {
        include proxy_params;
        proxy_pass http://unix:/home/tm3 <replace_user_here>/tasking-manager/tm3.sock;
    }
}
```

### Enable Config

```bash
sudo ln -s /etc/nginx/sites-available/tm3 /etc/nginx/sites-enabled/tm3
sudo rm /etc/nginx/sites-enabled/default
sudo service nginx restart
```

### Setup OAuth in OSM

Access here: https://www.openstreetmap.org/user/<your-username>/oauth_clients/new

```
Name: TM3_VBOX
Main Application URL: http://127.0.0.1
All permissions.
```

We want all permissions, and put in the applicable URL and Name for your installation.

Here is my token info:

```bash
Consumer Key: <OSM OAuth Consumer Key>
Consumer Secret: <OSM OAuth Consumer Secret>
Request Token URL: https://www.openstreetmap.org/oauth/request_token
Access Token URL: https://www.openstreetmap.org/oauth/access_token
Authorise URL: https://www.openstreetmap.org/oauth/authorize
```

The app should work if you are manually running gunicorn. Try it out via your NGINX endpoint. Then, shut down your gunicorn process.

### Create systemd Service
```bash
vim /etc/systemd/system/tm3.service
```

```bash
[Unit]
Description=tm3 gunicorn daemon
After=network.target
[Service]
User=tm3 <replace_user_here>
Group=www-data
WorkingDirectory=/home/tm3 <replace_user_here>/tasking-manager
Environment=TM_DB=postgresql://hottm:hottm@localhost/tasking-manager
Environment=TM_CONSUMER_SECRET=<OSM OAuth Consumer Secret>
Environment=TM_SECRET=<pick any value>
Environment=TM_CONSUMER_KEY=<OSM OAuth Consumer Key>
Environment=TM_ENV=Prod
ExecStart=/home/tm3 <replace_user_here>/tasking-manager/venv/bin/gunicorn -b unix:/home/tm3 <replace_user_here>/tasking-manager/tm3.sock -w 7 --timeout 179 manage:application
Restart=always
[Install]
WantedBy=multi-user.target
```

Set your environment variables, paths, and the correct user for your needs.

### Setup Prod in config.py

You are not HOT, so your production setup will be different. For my personal prod setup, I changed ProdConfig in config.py to:

```bash
class ProdConfig(EnvironmentConfig):
 APP_BASE_URL = 'http://127.0.0.1'
    API_DOCS_URL = f'{APP_BASE_URL}/api-docs/swagger-ui/index.html?' + \
                   'url=http://127.0.0.1/api/docs'
    LOG_DIR = '/var/log/tasking-manager-logs'
    LOG_LEVEL = logging.DEBUG
```

### Create Log Dir

```bash
sudo mkdir /var/log/tasking-manager-logs
sudo chmod a+rwx /var/log/tasking-manager-logs
```

### Initialize Service

```bash
sudo systemctl start tm3
sudo systemctl enable tm3
```

If you are having a problem, you can check the status of the service and look at the journal.

```bash
sudo systemctl status tm3
sudo journalctl -u tm3
```