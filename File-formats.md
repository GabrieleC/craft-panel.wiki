# File formats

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
```