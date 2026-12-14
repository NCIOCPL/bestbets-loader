## Run locally

Install Docker, Java, and [nvm](https://github.com/nvm-sh/nvm). From the
repository root:

```sh
nvm install
nvm use
npm ci
docker compose -f integration-tests/docker-bestbets-loader/docker-compose.yml up -d --wait
./integration-tests/bin/load-integration-data.sh
cd integration-tests
./bin/karate ./features
```

The loader uses the `integration-testing` branch of `bestbets-content`.
The tests expect 1,991 documents: 1,737 synonyms and 254 category displays.
Set `ELASTIC_SEARCH_HOST` for the loader and `KARATE_ESHOST` for Karate if
Elasticsearch is not at `http://localhost:9200`.

The disposable Elasticsearch 8.19.24 service disables security and listens
on localhost only. Do not use this configuration for production. Remove the
container and its data when finished:

```sh
docker compose -f integration-tests/docker-bestbets-loader/docker-compose.yml down -v
```

For deployment, install Node 24 and npm 11 with nvm; the loader's
`run/bestbets-loader.sh` selects the version in `.nvmrc` before starting.
Run it from the repository root.

The elastic-tools dependency currently pins a commit on the migration branch;
replace it with the final tested release reference after that project merges.
Its `minIndexesToKeep` option is not implemented.
