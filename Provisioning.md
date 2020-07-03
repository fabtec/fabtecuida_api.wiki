- Setup one instance for API server using ran by gunicorn inside dokku-docker container with heroku-like deployment interaction.
- Setup postgres database inside dokku-docker container accesible from API dokku app. This can also be deployed in a different instance and manage its connection with env vars in API dokku app instead.

### Procedure

1) Create instance in cloud provider.

2) Install [Docker](https://docs.docker.com/engine/install/ubuntu/):

```
# ubuntu
apt-get update
apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
apt-key fingerprint 0EBFCD88
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
apt-get update
apt-get install -y docker-ce
```

3) Install [Dokku](http://dokku.viewdocs.io/dokku/getting-started/installation/#1-install-dokku):

```
wget https://raw.githubusercontent.com/dokku/dokku/v0.20.4/bootstrap.sh;
sudo DOKKU_TAG=v0.20.4 bash bootstrap.sh
```

4) Setup Dokku:

```
# create dokku app
dokku apps:create fabtecuida_api
dokku apps:list
dokku config fabtecuida_api

# set default ports
dokku proxy:ports fabtecuida_api
dokku proxy:ports-add fabtecuida_api http:80:5000
dokku proxy:ports-remove fabtecuida_api http:37705:5000
dokku proxy:ports fabtecuida_api

# create postgres local server
dokku plugin:install https://github.com/dokku/dokku-postgres.git
dokku postgres:create fabtecuida_api_db
dokku postgres:link fabtecuida_api_db fabtecuida_api
dokku postgres:info fabtecuida_api_db
dokku apps:list

# deploy api from local

# set admin user
dokku run fabtecuida_api python manage.py migrate
dokku run fabtecuida_api python manage.py createsuperuser --email admin --username admin

# env vars
# - postgres connection info will be taken by django app from DATABASE_URL env var
#   already set by fabtecuida_api_db dokku app.
```
