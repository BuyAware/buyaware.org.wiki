# Uploading updates

## DB migrations
Apply migrations to mySQL DB by running:
`python manage.py migrate --settings buyaware.settings_deployment`

## git

## static files
During development static files are stored in buyaware.org/buyaware/common_static and all /static/ directories in application directories. When deployed, the files are served from buyaware.org/buyaware/static/. The files can be automatically collected in that directory by running `python manage.py collectstatic`.

**Sometimes modified static files are not updated (imported to the static directory)**, consequences can be:
* new js scripts are not working.
* new css styling is not applied.
* anything new in static files does not appear in production.
In this case delete all static files in buyaware.org/buyaware/static/ and collect them again.