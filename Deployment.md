On an EC2 Micro instance:

Install dependencies:

```sh
sudo -i

# Silence locale warnings.
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8

apt-get update
apt-get -qq install binutils gdal-bin git nginx libpq-dev postgresql-9.1-postgis python-psycopg2 virtualenvwrapper memcached python-gevent
pip install gunicorn
```

If `apt-get` could not create the default PostgreSQL cluster, run:

```sh
pg_createcluster 9.1 main --start
```

```
# https://code.djangoproject.com/ticket/16778
sed -i 's/#standard_conforming_strings = off/standard_conforming_strings = off/' /etc/postgresql/9.1/main/postgresql.conf
/etc/init.d/postgresql restart
```

Run commands as `postgres` to set up database:

```sh
su postgres
psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"
# https://docs.djangoproject.com/en/dev/ref/contrib/gis/install/#post-installation
POSTGIS_SQL_PATH=`pg_config --sharedir`/contrib/postgis-1.5
createdb -E UTF8 template_postgis
createuser --createdb deployer # Type "n" for all prompts
createlang -d template_postgis plpgsql
psql -d postgres -c "UPDATE pg_database SET datistemplate='true' WHERE datname='template_postgis';"
psql -d template_postgis -f $POSTGIS_SQL_PATH/postgis.sql
psql -d template_postgis -f $POSTGIS_SQL_PATH/spatial_ref_sys.sql
psql -d template_postgis -c "GRANT ALL ON geometry_columns TO PUBLIC;"
psql -d template_postgis -c "GRANT ALL ON geography_columns TO PUBLIC;"
psql -d template_postgis -c "GRANT ALL ON spatial_ref_sys TO PUBLIC;"
exit
```

Run commands as unprivileged user `deployer`:

```sh
su deployer
ssh-keygen # Press Enter for all prompts
echo "Add public key to private git submodule repository"
mkdir -p ~/repdb/logs
cd ~/repdb
git clone http://github.com/opennorth/represent-canada.git
cd represent-canada
git submodule update --init
mkvirtualenv repdb
pip install -r requirements.txt
createdb -T template_postgis repdb
cp settings_database.py.example settings_database.py
```

Edit `settings_databases.py` to provide DB settings, then:

    python manage.py syncdb
    python manage.py loadshapefiles
    cd deploy-sample
    cp gunicorn_settings.py ~/repdb/gunicorn_settings.py
    exit

Perform final steps as `root`:

    sudo -i
    cp repdb.nginx.conf /etc/nginx/sites-available/repdb.conf
    ln -s /etc/nginx/sites-available/repdb.conf /etc/nginx/sites-enabled/repdb.conf
    cp repdb.upstart.conf /etc/init/repdb-gunicorn.conf
    /etc/init.d/nginx reload
    start repdb-gunicorn
    exit