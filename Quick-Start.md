The easiest way to get started with SPECTRE is probably through Docker using the supplied docker-compose.yml file within the repository.

To get the container running, perform the following commands in the terminal:

```bash
cd ghosts-spectre
docker-compose up -d
```

The default URL will be `http://localhost:5002`

Note that a `_data` directory was created on your host machine, this folder is mapped from your host machine to the app/config folder inside the container. This makes it easier to load files for processing from your host machine that are accessible to the SPECTRE application running inside the container.