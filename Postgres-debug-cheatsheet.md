### Using Psql

- Launch psql
`psql -U admin default_database`

- List all database
`\ls` or `\l`

- Switch to connecting another database
`\c <db_name>`

- List all tables
`\dt`

- Create / delete database
`DROP DATABASE <db_name>;` don't forget the comma at the end, `CREAT DATABASE <db_name>;`.

- Loading data into Django application

    1. Backup the data in existing DB, if you haven't done so: `manage.py dumpdata > out.json`
    1. Change DB config, switch to new one
    1. Run Django `./manage.py migrate`
    1. Trim django management data table `echo "delete from auth_permission; delete from django_content_type;" | python manage.py dbshell`
    1. Now load the json backup file `manage.py loaddata out.json`
    1. Enjoy!
    1. You can also run commands above in one line: `./manage.py migrate && echo "delete from auth_permission; delete from django_content_type;" | python manage.py dbshell && ./manage.py loaddata <json_path>`

- Quit: `\q`

### Spinning up a postgres using docker

```sh
docker run -d \
    --name my-postgres \
    -e POSTGRES_DB=prod_09152020 \
    -e POSTGRES_USER=postgres \
    -e POSTGRES_PASSWORD=postgres \
    -e PGDATA=/var/lib/postgresql/data/pgdata \
    -v $(pwd)/postgres_data:/var/lib/postgresql/data \
    -p 5432:5432 \
    postgres:9.5
```

### Trouble Shooting 

- [Unable to drop database because of some auto connections to DB](https://stackoverflow.com/a/58562258/9814131).