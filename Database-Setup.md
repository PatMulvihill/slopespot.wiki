First make sure you have postgres installed and running. Then create the database:  
```bash
psql
# create database slopespot_dev;
# # CREATE DATABASE
```

We use [flask-migrate](https://github.com/miguelgrinberg/Flask-Migrate) to handle database migrations, so one command will bring the database up to speed with the latest migrations:  
```bash
python manage.py db upgrade
```

