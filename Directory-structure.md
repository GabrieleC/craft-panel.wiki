The following is the deployed directory structure:

<table border="1" id="bkmrk-directory-descriptio" style="border-collapse: collapse; width: 100%; height: 508px;"><tbody><tr style="height: 35px;"><td style="width: 14.6914%; height: 35px;">**Directory/file**</td><td style="width: 67.1605%; height: 35px;">**Description**</td><td style="width: 18.148%; height: 35px;">**Content example**

</td></tr><tr style="height: 57px;"><td style="width: 14.6914%; height: 57px;">**conf.json**</td><td style="width: 67.1605%; height: 57px;">Main configuration file

</td><td style="width: 18.148%; height: 57px;">*(see file formats page)*

</td></tr><tr style="height: 147px;"><td style="width: 14.6914%; height: 147px;">**repository/**</td><td style="width: 67.1605%; height: 147px;">Executables repository, contains JREs and Minecraft server versions. Use a flat hierarchy, each jre/server versions is unique by name. JREs are kept as uncompressed folders to be pointed by symbolic links in servers directories.

This directory contains repo.json, which holds compatibility information to correctly pair server jars with compatible JREs.

</td><td style="width: 18.148%; height: 147px;">jre\_1  
jre\_2  
server-1.0.0.jar  
server-2.0.0.jar  
repo.json

</td></tr><tr style="height: 109px;"><td style="width: 14.6914%; height: 109px;">**servers/**</td><td style="width: 67.1605%; height: 109px;">This directory contains:

- a directory for each server. Each server directory is named after server UUID
- "servers.json" file, which holds relevant data for each server. Each server is identified by its UUID
- a file named "init.log" in the "logs" sub-directory, which contains logs produced during the "init settings" step of server creation

</td><td style="width: 18.148%; height: 109px;">servers.json  
uuid-1

|-- logs

 |-- init.log  
uuid-2

|-- logs

 |-- init.log

</td></tr><tr style="height: 125px;"><td style="width: 14.6914%; height: 125px;">**snapshots/**</td><td style="width: 67.1605%; height: 125px;">This directory contains servers snapshots. Each server has its own sub-directory named after the server uuid. In each sub-directory there is a directory for each snapshot, named after the snapshot timestamp.

</td><td style="width: 18.148%; height: 125px;">uuid-1

|-- ts-1

|-- ts-2

uuid-2

|-- ts-3

</td></tr><tr style="height: 35px;"><td style="width: 14.6914%; height: 35px;">**logs/**</td><td style="width: 67.1605%; height: 35px;">Directory for backend logs</td><td style="width: 18.148%; height: 35px;"></td></tr></tbody></table>

Each server directory contains four different type of resources:

<table border="1" id="bkmrk-type-resources-descr" style="border-collapse: collapse; width: 100%;"><tbody><tr><td style="width: 17.1605%;">**Type**</td><td style="width: 19.321%;">**Resources**</td><td style="width: 63.5186%;">**Description**</td></tr><tr><td style="width: 17.1605%;">**Executable**</td><td style="width: 19.321%;">jre  
minecraft-server.jar</td><td style="width: 63.5186%;">Main minecraft jar and a jvm capable of running it. They could be symbolic links to actual resources stored in another directory. Links allows executable sharing across servers, reducing required storage and enabling fast versions swaps.

Server jar and JRE versions must match according to a given compatibility matrix.

</td></tr><tr><td style="width: 17.1605%;">**Support**</td><td style="width: 19.321%;">libraries/  
versions/</td><td style="width: 63.5186%;">Support resources are automatically extracted by the main jar at startup. They are "libraries" directory, which contains dependencies required by minecraft server, and "versions" directory, which contains the actual minecraft server jar. In fact, the main server jar is only a container for these two resources, and not the actual server. When executed, the main jar extract resources and then proceed to execute the actual server jar in "versions" folder.

Support resources can be safely deleted, because they will be recreated at next startup.

</td></tr><tr><td style="width: 17.1605%;">**Data**</td><td style="width: 19.321%;">world/  
logs/  
usercache.json</td><td style="width: 63.5186%;">All server data is composed by the world directory, which contains the match information, logs and an extra "usercache.json" file.

</td></tr><tr><td style="width: 17.1605%;">**Configuration**</td><td style="width: 19.321%;">eula.txt  
server.properties  
banned-ips.json  
banned-players.json  
whitelist.json  
ops.json</td><td style="width: 63.5186%;">- eula.txt - a property file with only one property, must be set to true to accept eula license, otherwise server will refuse to start
- server.properties - main server configuration
- ops.json - an extra configuration file in json format
- banned-ips/banned-players/whitelist jsons - server access authorization

</td></tr></tbody></table>

The simplest way to initialize a new Minecraft server is to create a new directory containing executables and the eula.txt file set to true, then execute the server. All the other resources will be automatically created with default values.