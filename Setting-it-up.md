## First steps

1. Build or grab the binary version of the plugin.
2. Add it to the folder RODA_HOME/config/plugins/ (create it if it does not exist)
3. Change the `roda-core.properties` file, more info below.
4. Restart RODA and DBVTK

## Changes to `RODA_HOME/config/roda-core.properties`

These properties are used to set up integration with the [Database Visualization Toolkit](https://github.com/keeps/db-visualization-toolkit), and they enable:

* creating/removing database DIPs in RODA (and DBVTK)
* previewing the databases in the DBVTK

Also check the [configuration info](https://github.com/keeps/db-visualization-toolkit/wiki/Configuration) for the DBVTK.

### DIP creation, access and removal parameters

The following properties should be added/changed on `roda-core.properties`.

```
# Solr, used to load the database into the DBVTK
# address must be reachable from: RODA
# address should not be reachable from: client
core.plugins.dbptk.solr.hostname = 127.0.0.1
core.plugins.dbptk.solr.port = 8983
core.plugins.dbptk.zookeeper.hostname = 127.0.0.1
core.plugins.dbptk.zookeeper.port = 9983

# DBVTK, used to redirect the user to the database
# address must be reachable from: client
core.plugins.dbptk.visualization.openHostname = 127.0.0.1
core.plugins.dbptk.visualization.openPort = 9999

# DBVTK, used to remove database when DIP is removed
# address must be reachable from: RODA
# address should not be reachable from: client
core.plugins.dbptk.visualization.deleteHostname = 127.0.0.1
core.plugins.dbptk.visualization.deletePort = 9999


# DIP access metadata
dip.dbptk.openExternalURL: http://{{openHostname}}:{{openPort}}/index.html#database/{{database}}

# DIP removal metadata
dip.dbptk.deleteExternalURL: http://{{deleteHostname}}:{{deletePort}}/api/v1/manage/database/{{database}}
dip.dbptk.deleteExternalURL.method: DELETE

# Credentials provided to DBVTK to delete the DIP
dip.dbptk.credentials.username: admin
dip.dbptk.credentials.password: roda
```