
## First

Rename 'project_' into something more apropriate, then search and change
 the word 'project_' in a few files:
- manage.py
- settings.py
- configs/entrypoint.sh (the uwsgi command)

Use `dependencies_pip.txt` to create the environment, and then pip freeze it
to `requirements.txt`.

## Environment variables

Environment variables are stored in the `.env` file, override them on the
server in production.

### General settings

When switching from dev to prod, this are the settings you want to change
 in `.env`:
```
# simple django debug option
DEBUG=1
# if DB is not postges, it will be sqlite by default
DB_IS_POSTGRESQL=0
# set 1: when you have properly configured an email to be
# used by your web site like a "no-replay@my_site.com"
# set 0: the emails sent will be emulated in console
EMAIL_IS_CONFIGURED=0
# Set SSL=1 in production only, so nginx will automatically get a SSL certificate if other settings:
# ACME_DEFAULT_EMAIL, SITE_IP, DOMAIN, ALLOWED_HOSTS are correctly set, and the server provider too.
SSL=0
```
#### About DEBUG

when ON (1) Dev mode:
- locally within docker-compose: the site is served by gunicorn only on 0.0.0.0:8000, so, no statics !
- locally with ./manage.py runserver: it works normally with the dev server from django (normal way in dev)

when OFF (0) Production mode:
- the statics are served by nginx, throught uWSGI instead of gunicorn, it is not supposed to be used in dev.

The other settings are quite self-explainatory.

## Tests

`coverage run ./manage.py test -v 2` # [-v 2 ] is for verbose

`coverage report` to see the report

## Reminders

Delete all 'none' tagged docker images:
```sh
docker rmi $(docker images -f "dangling=true" -q)