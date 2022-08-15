The easiest way to get started with SPECTRE is probably through Docker using the supplied docker-compose.yml file within the repository.

First, look at appsettings.json - there is a configuration value for the already running GHOSTS API URL `"GhostsApiUrl": "http://host.docker.internal:52388",` - change this to suit your currently running install. The other value will be for your running instance of postgres, under `DefaultConnection`, change the Host value here as well.

To get the container running, perform the following commands in the terminal:

```bash
cd ghosts-spectre
docker-compose up -d
```

The swagger URL will be `http://localhost:5002/swagger`.

Note that a `_data` directory was created on your host machine, this folder is mapped from your host machine to the app/config folder inside the container. This makes it easier to load files for processing from your host machine that are accessible to the SPECTRE application running inside the container. There are several files here by default:

1. **setup.sql** - this will be used to generate the required tables for the ML datasets
2. **personas.csv** - this is in the format:

```csv
name,tag,low,high
Sports,Recreation,50,90
```

High and low represent that limits for the random values generated for that preference within this persona. So for a "Sports" persona, values between 50 and 90 will be generated.

3. **sites.csv** - this is a list of websites in order of browsing traffic
4. **categories.csv** - this file provides categorization for the above sites file, so for every site, there is at least one category that it belongs

***

On install, SPECTRE doesn't know anything about NPCs, so the flow will be to:

1. Import existing GHOSTS NPCs from an already running GHOSTS instance
2. Randomly assign those NPCs personas and corresponding preference values

These first two steps are done via `/agents/sync`, pulling all users into SPECTRE from GHOSTS via the latter system's API, randomly assigning them a persona, and then the appropriate tags.

3. Tune browsing timelines to match those personas and preferences accordingly by generating a new updated timeline

This is done via `/BrowseRecommendations` which runs a browse recommendation ML job

4. Which then GHOSTS proper can send back down to the corresponding client