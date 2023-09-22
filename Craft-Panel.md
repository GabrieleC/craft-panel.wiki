# Directory structure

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

The simplest way to initialize a new Minecraft server is to create a new directory containing executables and the eula.txt file set to true, then execute the server. All the other resources will be automatically created with default values.# Operations

The control panel must allow the following operations on servers:

- list/detail/create/delete \*
- stop/start \*
- read/write configuration \*
- update server information
- read log
- backup and restore
- upgrade/downgrade version

*(\*) - required in MVP*

##### Create new server

Creation operation add server entry in servers.json synchronously and immediately returns, actual server provisioning is an asynchronous operation, because it requires time to initialize the new server.

In case of creation errors, the user could retry it using the retry-create operation.

**create (name, version, seed): uuid**

1. check if provided version is available in repo
2. generate uuid
3. determine next unique port using range configured in main conf file (must be a serialized operation)
4. update nextPort in servers.json
5. write entry in servers.json with status "provisioning"
6. asynchronously execute internal provisioning procedure (do not wait for outcome)
7. return response immediately

**retry-create (uuid)**

1. asynchronously execute internal provisioning procedure
2. return response immediately

**provision (uuid) \[internal procedure\]**

1. read server data from servers.json
2. clear errorMessage in servers entry (if any)
3. create directory
4. link jre and server based on version compatibility data
5. run server in --initSettings mode using *execSync()* and persist init log (note: specify timeout option)
6. set eula.txt to true
7. set online mode to false in server.properties
8. set proper values in server.properties: 
    - server-port *(automatically allocated)*
    - enable-rcon=true
    - rcon.port *(automatically allocated)*
    - rcon.password=password
    - online-mode=false
    - spawn-protection=0
    - seed-level=&lt;user defined seed&gt; *(set only if user seed is provided)*
9. set status "created" in servers.json entry

In case of errors set errorMessage and "creation\_error" status in servers.json entry.

##### Servers list / details

**list(uuid \[optional\]): { servers }**

1. read servers.json (filter by uuid if provided)
2. determine running status by reading PID file (if any) and querying O.S.
3. map to output (response fields: name, version, status, running, port)

##### Delete server

Server deletion consist of deletion of related folder from servers directory and deletion of server entry from servers.json file. Before physical deletion the server is marked as "to\_delete" in servers.json entry. If the delete operation isn't successful, the servers is marked as deleted anyway.

**delete (uuid)**

1. reject request if user isn't owner or admin
2. reject request if server is running or in provisioning
3. set status "to\_delete" in servers.json *(logical delete)*
4. delete directory
5. remove entry from servers.json

<span style="color: #008000;">*Next improvement: to allow server post-deletion restore the entry in server.json has to be set to "deleted" status instead of be completely removed. A restore operation could re-create previously delete server starting from its last backup (done before folder deletion). <span style="color: #ff0000;">-&gt; better to implement post-deletion without deleting server dir at all?</span>*</span>

##### Update server

**update (uuid, name)**

1. reject request if user isn't owner or admin
2. update server information

##### Read / write configuration

Interface for server properties DTO:

```
interface PropertiesDTO {
  key: string;
  value: string;
}
```

**get-server-properties (uuid)**

Returns server properties content by server uuid.

**update-server-properties (uuid)**

Get properties and write on server properties file.

<span style="color: #ff0000;">Add other configuration files</span>

##### Start / stop server

**start (uuid)**

1\. If server is already running, return error  
2\. Run server using *spawn()* API with the following options:

```js
{
  detached: true,
  stdio: 'ignore',
  windowsHide: true,
  cwd: '<server directory path>'
}
```

and the following CLI parameters (get port-number from servers entry):

```
./jre/bin/java -jar server.jar --nogui --port <port-number>
```

3\. write in server entry the pid and set stopping to false

**stop (uuid, force)**

This operation is completely asynchronous, response is returned immediately.

1. If server isn't running, return error
2. read pid from server entry
3. send signal 15 to process, or signal 9 in case *force=true*
4. set stopping flag to true in server entry
5. await for process exit with timeout: 
    - in case of successful process exit, clear pid field in server entry and set stopping field to false
    - in case of timeout hit, give up

##### Snapshots

**create-snapshot(uuid):**

1. acquire server uuid lock
2. throw error if server is running
3. determine timestamp using the current one
4. throw error if a snapshot with same timestamp already exists
5. create snapshot directory with current timestamp
6. copy data and conf files

##### Version upgrade

1. return error if target version is less than old version (upgrade only)
2. create a snapshot
3. acquire server uuid lock (to block server operations like start or snapshots)
4. return error if server is running
5. unlink old version executables
6. clean support resources
7. link new version executables
8. update version in servers.json entry
9. perform configuration upgrade (if needed)# File formats

##### servers.json

Servers database.

- **uuid**: unique identified for a server
- **version**: Minecraft server version
- **name**: server name as input by user
- **owner**: server owner name
- **note**: user defined notes
- **port**: server tcp port (automatically allocated by server provisioning)
- **rconPort**: server remote connection port (automatically allocated by server provisioning)
- **errorMessage**: contains details regarding errors that exits on the server (if any)
- **pid**: current server process PID. This field is set at process startup and cleared after process exit. In case of crashes the value could exists even though no process is running.
- **stopping**: a flag indicating whether the server is currently stopping

```Typescript
interface Servers {
	nextPort: number;
    nextRconPort: number;
	instances: Server[];
}

interface Server {
	uuid: string;
    name: string;
    version: string;
    owner: string;
    seed?: string;
    note?: string;
    creationDate: Date;
    port: number;
    rconPort: number;
	status: "provisioning" | "created" | "creation_error" | "to_delete";
	errorMessage?: string;
    pid?: number;
    stopping: boolean;
}
```

Example content:

```JSON
{
  nextPort: 25567,
  instances: [
    {
      uuid: "abc-123-def",
      version: "1.0.0",
      name: "Magic world",
      owner: "User-1",
      note: "This is a magic World!",
      creationDate: "2022/01/05 15:20"
      port: 25565,
      rconPort: 25665,
      status: "created",
      pid: 1234,
      stopping: true
    },
    {
      uuid: "ghi-456-lmn",
      version: "2.0.0",
      name: "Enchanted world",
      owner: "User-2",
      creationDate: "2022/01/04 10:00"
      port: 25566,
      rconPort: 25666,
      status: "creation_error"
      errorMessage: "Error during server init, see related log file for futher information",
      stopping: false
    }
  ]
}
```

##### conf.json

Main configuration file.

- <div><div>**backendPassword**: backend services authorization password</div></div>
- **endpointPort:** port used to expose REST endpoint to clients
- **portsRange**: range of ports to be allocated for servers
- **rconPortsRange**: range of ports to be allocated for servers remote connection protocol
- **users**: list of application users

```
interface Conf {
	backendPassword: string,
	endpointPort: number,
	portsRange: [number, number],
    rconPortsRange: [number, number],
    users: string[]
}
```

```JSON
{
  	"backendPassword": "password",
    "endpointPort": 5000,
    "portsRange": [25565, 25665],
    "rconPortsRange": [25700, 25799],
  	"users": ["User-1", "User-2"]
}
```

##### repo.json

This file is a map with server version as key and compatible jre directory name as value. Each entry format is the following: *"server-version": "jre-directory-name"*.

```
interface Repo {
  [keys: string]: string;
}
```

```JSON
{
  "1.0.0": "openjdk-1.8.0",
  "2.0.0": "oraclejdk-1.9.0"
}
```# Versions characteristics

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