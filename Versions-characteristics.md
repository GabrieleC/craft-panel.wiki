The following are Minecraft server characteristics which **can vary across server versions**. Some of craft-panel operations may have to take into account these differences.

##### Data files

Data files can vary in number of files, their name and their internal format.

Has impact on the following operations:

- Snapshot creation: must know which files to include in the snapshot

##### Configuration files

Configuration files can vary in number of files, their name and their internal format.

Has impact on the following operations:

- Server provisioning: initial configuration write
- Server version change (both upgrade and downgrade): configuration has to be migrated to target version
- EasyConf component in the UI: must match current version capabilities and format
- Snapshot creation: must know which files to include in the snapshot

##### Launch parameters

Launch parameters are the CLI parameters used when starting server process.

Has impact on the following operations:

- Server provisioning: which parameters to use for server initialization
- Server start: which parameters to use to launch the server

##### Semantic versioning

Minecraft versions adhere to semantic versioning.

Has impact on the following operations:

- Server version change: must compare versions to distinguish upgrade and downgrade requests