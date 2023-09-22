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
9. perform configuration upgrade (if needed)