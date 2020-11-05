## Requirements
- [Visual Studio 2019](https://visualstudio.microsoft.com/es/vs/)
- [MariaDB](https://downloads.mariadb.org/)

## Installation

1. Put `outbreak` folder in your folder resources
2. Add the framework in your `server.cfg`

It should look like this
```cfg
ensure mapmanager
ensure spawnmanager
ensure sessionmanager
ensure chat
ensure rconlog
ensure baseevents
ensure outbreak
```

3. Add database `outbreak.sql` to your host
4. Open file `outbreak.sln` with Visual Studio
5. Establish the connection to the database in `Server/Config/Config.cs`
6. `Build Solution` for save changes