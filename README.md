# Athena Auth System

This is the auth system powering Athena - the fake organization I made up that created Aegis. This repo simply contains a compose file to run a development version of Keycloak alongside a database that is used to persist the info within that container.

# Running

To get this auth system running and ready to be used by other Athena repositories, you simply need to start the compose file by running the following command in the root of the repository

```shell
docker compose up --build
```

Nothing else is required! The athena realm will automatically be seeded from the `realm-export.json` file found in this repository. 


