## Exporting data

We should export data with natural foreign keys and without useless information like sessions and admin history. This means it should be easy to import into existing Django databases.

``` bash
python manage.py dumpdata --natural-foreign -e sessions -e admin > developer-data.sql
```

Last time it was `217MB`.

## Importing data

Given a friendly data file, e.g. created using the command above, importing is simple. Assuming an empty database:

``` bash
python manage.py migrate --noinput
python loaddata developer-data.sql
```
