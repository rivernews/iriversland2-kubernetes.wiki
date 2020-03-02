Spin up redis cli `redis-cli`.

- Check overall usage across each db number: `INFO keyspace`
- Select db: `SELECT <db num>`
- List keys `KEYS <regex>`
- Show value `MGET "<key>" "<key2>" ...`, e.g. `mget "bull:cronjobs:completed"`.
- Clean all keys in current db `FLUSHDB`, or clean all db `FLUSHALL`
- PubSub - list all current available channel: `PUBSUB CHANNELS`.
- List all client `CLIENT LIST`. Kill client: `CLIENT KILL ADDR host:port`, or `CLIENT KILL ID idOfClient`.