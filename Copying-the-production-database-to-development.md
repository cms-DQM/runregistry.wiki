## Introduction

For debugging, it might be helpful to have a copy of the [production data](https://cmsrunregistry.web.cern.ch/) in [the development instance](https://dev-cmsrunregistry.web.cern.ch/), in order to check the effect a change has in the original data.


## Requirements

To make this copy, you will be needing:

- `dropdb`, `createdb`, `pg_dump`, `psql`, which come with a `postgresql` installation. 
- The `oc` binary, [here's](https://paas.docs.cern.ch/1._Getting_Started/5-installing-cli/) how to install it.
- Access to CERN's DBoD database, meaning that if you are outside CERN's network, you will have to [tunnel](https://abpcomputing.web.cern.ch/guides/sshtunnel/).
- A fast internet connection, as this method works by extracting and then inserting the data via a pipe (this is "easier" to do, and the alternative is to [stop the production database](https://www.postgresqltutorial.com/postgresql-administration/postgresql-copy-database/), which is not ideal).

> [!NOTE]
> `lxplus` covers all requirements, and works fine with this procedure.


## Procedure 

### DBoD to DBoD

> [!NOTE]
> Since we're copying from one database to another in the same host, we just set the `PG` variables once, and they are re-used for all postgres-related commands. 

```bash
# Replace with the actual configuration
export PGPASSWORD=
export PGUSER=
export PGHOST=
export PGPORT=

# Replace with the login command you copy from https://paas.cern.ch
oc login --token=sha256~<token> --server=https://api.paas.okd.cern.ch

oc project dev-cmsrunregistry && \
oc scale deploy runregistry-backend --replicas=0 && \  # Stop the currently running dev instance
dropdb 'runregistry_database_dev' && \  # Drop its database
createdb 'runregistry_database_dev' && \  # Create an empty one in its place
pg_dump -d 'runregistry_database' | psql 'runregistry_database_dev' && \  # Dump the production db into the dev one via a pipe
oc scale deploy runregistry-backend --replicas=1  # Bring up the dev instance again

unset PGPASSWORD
unset PGUSER
unset PGHOST
unset PGPORT
```

### DBoD to local postgres instance

On your local machine

```bash
PGPASSWORD=<local postgres password> dropdb run_registry -U postgres
PGPASSWORD=<local postgres password> createdb run_registry -U postgres
PGHOST=<DBoD hostname> PGPASSWORD=<DBoD pass> PGPORT=<DBoD port> PGUSER=<DBoD username> pg_dump -d 'runregistry_database' | PGPASSWORD=<local postgres password> PGUSER=<local postgres user> PGHOST=localhost psql 'run_registry'
```