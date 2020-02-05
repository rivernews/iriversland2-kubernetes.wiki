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

### Trouble Shooting 

- [Unable to drop database because of some auto connections to DB](https://stackoverflow.com/a/58562258/9814131).