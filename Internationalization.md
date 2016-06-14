# Setup

## settings
Open buyaware.org/buyaware/settings.py and make sure you have

`USE_I18N = True`

make sure the i18n templates context processor is inside the TEMPLATES setting

    TEMPLATES = [
        {
            ...
            'OPTIONS': {
                'context_processors': [
                    ...
                    'django.template.context_processors.i18n',
                ],
            },
        },
    ] 

make sure the locale middelware is in the correct position

    MIDDLEWARE_CLASSES = (
        ...
        'django.contrib.sessions.middleware.SessionMiddleware',
        'django.middleware.locale.LocaleMiddleware',
        'django.middleware.common.CommonMiddleware',
        ...
    )

Next, specify the languages you would like to use. Don't forget to add `from django.utils.translation import ugettext_lazy as _` at the top of the file. For our settings.py, we need to use ugettext_lazy because the other function (ugettext) would cause import loops. In general, you should use ugettext_lazy in your model.py and forms.py files as well.

    LANGUAGES = (
        ('en', _('English')),
        ('ca', _('Catalan')),
    )

It is possible to specify the default language which is the reference language for the translations. 'en-us' is the default.

`LANGUAGE_CODE = 'en-us'`

You can specify other paths where the context processor should look for language files in `LOCALE_PATHS`. for example

    LOCALE_PATHS = (
        os.path.join(BASE_DIR, 'locale'),
    )


## create message files
`$ python manage.py makemessages -l <language_code>`

\<language_code\> : for example en or de

**makemessages** looks up all the defined languages in settings.py and creates the appropriate folder tree and files in each app that has a 'locale' directory. If the files already exist than it adds the new messages that require a translation to the old file.

`$ python manage.py compilemessages -l <language_code>`

**compilemessages** transforms the text type .po files into binary .mo files. This enhances performance.

# Usage

## template tags
`{% load i18n %}`

Loads all the template tags for internationalization.

`{% trans "Message in original language" %}`

Defines a translatable message.

## Managing translation files
This is a gui editor for .po translation files: [Poedit](https://poedit.net)

Gnu gettext reference documentations: [gettext](https://www.gnu.org/software/gettext/manual/html_node/sh.html#index-gettext)