## Dump data in a useful way

Last time it was `217MB`.

``` bash
python manage.py dumpdata --natural -e contenttypes -e auth.Permission -e sessions -e admin > developer-data.sql
```


