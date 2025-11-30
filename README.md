# pg_runtime
PostgreSQL for Docker

# Run

```bash
docker run --name cs-postgres -p 5432:5432 -e POSTGRES_PASSWORD=cs-password -d postgres
```

## psql

```bash
docker run -it --rm --network cs-network -p 5432:5432 postgres psql -h cs-postgres -U postgres
```


