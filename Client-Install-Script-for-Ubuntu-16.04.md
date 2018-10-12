The following commands can be copy / pasted into the fresh Ubuntu 16.04 installation and it will end with a locally running version of the Tasking Manager 3 client application.

<pre>
sudo apt-get update &&
sudo apt-get -y upgrade &&
sudo add-apt-repository ppa:jonathonf/python-3.6 &&
sudo apt-get update &&
sudo apt-get -y install python3.6 &&
sudo apt-get -y install python3.6-dev &&
sudo apt-get -y install python3.6-venv &&
sudo apt-get -y install curl &&
curl -sL https://deb.nodesource.com/setup_6.x > install-node6.sh &&
sudo chmod +x install-node6.sh &&
sudo ./install-node6.sh &&
sudo apt-get -y install nodejs &&
sudo npm install gulp -g &&
npm i browser-sync --save &&
sudo apt-get -y install postgresql-9.5 &&
sudo apt-get -y install libpq-dev &&
sudo apt-get -y install postgresql-server-dev-9.5 &&
wget http://postgis.net/stuff/postgis-2.2.4dev.tar.gz &&
tar -xvzf postgis-2.2.4dev.tar.gz &&
sudo apt-get -y install libxml2 &&
sudo apt-get -y install libxml2-dev &&
sudo apt-get -y install libgeos-3.5.0 &&
sudo apt-get -y install libgeos-dev &&
sudo apt-get -y install libproj9 &&
sudo apt-get -y install libproj-dev &&
sudo apt-get -y install libgdal1-dev &&
sudo apt-get -y install libjson-c-dev &&
cd postgis-2.2.4dev &&
./configure &&
make &&
sudo make install &&
cd .. &&

sudo apt-get -y install git &&
git clone --recursive https://github.com/hotosm/tasking-manager.git &&
cd tasking-manager/ &&
python3.6 -m venv ./venv &&
. ./venv/bin/activate &&
pip install --upgrade pip &&
pip install -r requirements.txt &&

echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p &&

sudo -u postgres psql -c "CREATE USER hottm WITH PASSWORD 'hottm';" &&
sudo -u postgres createdb -T template0 tasking-manager -E UTF8 -O hottm &&
sudo -u postgres psql -d tasking-manager -c "CREATE EXTENSION postgis;" &&
export TM_DB="postgresql://hottm:hottm@localhost/tasking-manager" &&
export TM_CONSUMER_KEY="VLm4AmuigZODSZQSEEdarv8LhFi4NFodc9JbvvEl" &&
export TM_CONSUMER_SECRET="hkS6CwbTJjpwPeIuVJemj4Y5H2WoXYYpiSUBVlhO" &&
export TM_ENV="Dev" &&
export TM_SECRET="45dfHJJ456dRh378gGFergeqrgtDFGerterRte" &&
./venv/bin/python3.6 manage.py db upgrade &&

cd client/ &&
npm install &&
gulp build &&
cd ../ &&
venv/bin/python manage.py runserver -d
</pre>

Note: Last reviewed June 16, 2018 after experience of problems installing, but worked as expected, can copy/paste the above to a working TM3 install in a VirtualBox VM with desktop lubuntu 16.04.2 iso installed.

If you prefer to use the client only development features you can use Gulp to run the client:

<pre>
cd client/ &&
npm install &&
gulp build &&
gulp run
</pre>

This will start the server locally, but many of the URLs will point to the live instance. So the next thing you will need to do is go to `https://www.openstreetmap.org/user/add your OSM username here/oauth_clients/new` and create a client with an application name and URL that users will see when logging into your application (if you are testing locally, then you can just add your GitHub or other website to the URL). The only permissions box that needs to be checked is `Read their user preferences`. After registering your application on that page, you will be given a consumer key and consumer secret that are used in authenticating. Now add those to your environment along with a few other variables to signal that you want to run the server locally (never use these value for a production machine or any machine exposed to the internet):

<pre>
export TM_DB="postgresql://hottm:hottm@localhost/tasking-manager" &&
export TM_CONSUMER_KEY="VLm4AmuigZODSZQSEEdarv8LhFi4NFodc9JbvvEl" &&
export TM_CONSUMER_SECRET="hkS6CwbTJjpwPeIuVJemj4Y5H2WoXYYpiSUBVlhO" &&
export TM_ENV="Dev" &&
export TM_SECRET="45dfHJJ456dRh378gGFergeqrgtDFGerterRte"
</pre>

Limited Email sending can be enabled via something as simple as a gmail account, otherwise these variable should be set to your environment.

<pre>
export TM_SMTP_HOST="smtp.gmail.com"
export TM_SMTP_PORT="587"
export TM_SMTP_USER="yourgmailnamehere@gmail.com"
export TM_SMTP_PASSWORD="yourpasswordhere"
</pre>

To run the server, you can now navigate back into the top directory of the tasking manager and use python to start it:

<pre>
cd ../ &&
venv/bin/python manage.py runserver -d
</pre>

If you need to access administrator functions within the tasking manager, you will need to make yourself an administrator. Before you run these tasks, ensure you have successfully logged into the tasking manager with your OSM account.

<pre>
sudo -u postgres psql -d tasking-manager -c "UPDATE users SET role = 1 WHERE username = 'yourosmusername';"
</pre>

Finally, if you wish to access your development tasking manager from another computer on your network, include a host parameter when running the server:

<pre>
venv/bin/python manage.py runserver --host 0.0.0.0 -d
</pre>