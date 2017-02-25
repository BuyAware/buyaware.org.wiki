# Uploading updates

## DB migrations
Apply migrations to mySQL DB by running:
`python manage.py migrate --settings buyaware.settings_deployment`

## custom python
Use the custom python install that's in `~/custom-python`

* for pip: `~/custom-python/bin/pip` (use this to install python add-ons for the deployment server)
* for python: `~/custom-python/bin/python`

To run the development server also use the custom python as so: `~/custom_python/bin/python ~/buyaware/manage.py runserver 127.0.1:62129` (check panel under "websites" for exact port number)

## git

## static files
During development static files are stored in buyaware.org/buyaware/common_static and all /static/ directories in application directories. When deployed, the files are served from buyaware.org/buyaware/static/. The files can be automatically collected in that directory by running `python manage.py collectstatic`.

**Sometimes modified static files are not updated (imported to the static directory)**, consequences can be:
* new js scripts are not working.
* new css styling is not applied.
* anything new in static files does not appear in production.
In this case delete all static files in buyaware.org/buyaware/static/ and collect them again.