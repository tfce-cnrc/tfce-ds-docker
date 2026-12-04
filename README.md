Derived from the [original docker repo for Team Fortress 2](https://github.com/CM2Walki/TF2).

# Supported tags and respective `Dockerfile` links
-	[`base`, `latest`, (*trixie/x64/Dockerfile*)](https://github.com/canaric/tfce-docker/blob/master/trixie/x64/Dockerfile)
-	[`metamod-x64` (*trixie/x64/Dockerfile*)](https://github.com/canaric/tfce-docker/blob/master/trixie/x64/Dockerfile)
-	[`sourcemod-x64` (*trixie/x64/Dockerfile*)](https://github.com/canaric/tfce-docker/blob/master/trixie/x64/Dockerfile)

# What is Team Fortress: Canaric Edition?
A mod for Team Fortress 2, where nine distinct classes provide a broad range of tactical abilities and personalities. This mod reimagines the base game with personal direction emphasizing variety, fun, and skill.
This Docker image contains the dedicated server of the game.

>  [TF2 (Original Game)](https://store.steampowered.com/app/440/Team_Fortress_2/)

<img src="https://1000logos.net/wp-content/uploads/2020/09/Team-Fortress-2-logo.png" alt="logo" width="300"/></img>

# How to use this image
## Hosting a simple game server

Running on the *host* interface (recommended):<br/>
```console
$ docker run -d --net=host --name=tfce-dedicated -e SRCDS_TOKEN={YOURTOKEN} canaric/tfce-docker
```

Running using a bind mount for data persistence on container recreation:
```console
$ mkdir -p $(pwd)/tf-data
$ chmod 777 $(pwd)/tf-data # Makes sure the directory is writeable by the unprivileged container user
$ docker run -d --net=host -v $(pwd)/tf-data:/home/steam/tfce-dedicated/ --name=tfce-dedicated -e SRCDS_TOKEN={YOURTOKEN} canaric/tfce-docker
```

Running multiple instances (increment SRCDS_PORT and SRCDS_TV_PORT):
```console
$ docker run -d --net=host --name=tfce-dedicated2 -e SRCDS_PORT=27016 -e SRCDS_TV_PORT=27021 -e SRCDS_TOKEN={YOURTOKEN} canaric/tfce-docker
```

`SRCDS_WORKSHOP_AUTHKEY` **is required to use workshop features:**  
[https://steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey)<br/>

**It's also recommended to use "--cpuset-cpus=" to limit the game server to a specific core & thread.**<br/>
**The container will automatically update the game on startup, so if there is a game update just restart the container.**

### Using docker compose
Instead of using `docker run`, you can use `docker compose` as well, which removes the need for manually running long commands or scripts, especially useful if you want multiple servers.
An example docker-compose.yml is provided below.
```yaml
services:
  tfce:
    # Allocates a stdin (docker run -i)
    stdin_open: true
    # Allocates a tty (docker run -t)
    tty: true
    # Max CPUs to allocate, float, so e.g. 3.5 can be set.
    cpus: 4
    # Specific CPUs to allocate, 0-3 is first 4 CPUs, "0,1,2,3" can be used as well
    cpuset: 0-3
    # Use the host network, RECOMMENDED.
    network_mode: host
    # Binds /srv/tfce-dir to /home/steam/tfce-dedicated in the container
    volumes:
      - /srv/tfce-dir:/home/steam/tfce-dedicated
    container_name: tfce-dedicated
    environment:
      SRCDS_TOKEN: "0123456789DEADB33F"
      SRCDS_PW: "examplepassword"
      # Rest of your env vars...
    image: canaric/tfce-docker:latest
```
This will create a container called `tfce-dedicated`, with a bind mount for persistent data. This is especially recommended with compose, as `docker compose down` ***removes*** the defined containers.<br/>
For environment variables, you can also use an `.env` file.

# Configuration
## Environment Variables
Feel free to overwrite these environment variables, using -e (--env): 
```dockerfile
SRCDS_RCONPW="changeme" (value can be overwritten by tf/cfg/server.cfg) 
SRCDS_PW="changeme" (value can be overwritten by tf/cfg/server.cfg) 
SRCDS_PORT=27015
SRCDS_TV_PORT=27020
SRCDS_IP="0" (local ip to bind)
SRCDS_FPSMAX=300
SRCDS_TICKRATE=66
SRCDS_MAXPLAYERS=14
SRCDS_REGION=3
SRCDS_STARTMAP="ctf_2fort"
SRCDS_HOSTNAME="New TF Server" (first launch only)
SRCDS_WORKSHOP_AUTHKEY="" (required to load workshop maps)
SRCDS_CFG="server.cfg"
SRCDS_MAPCYCLE="mapcycle_default.txt" (value can be overwritten by tf/cfg/server.cfg)
SRCDS_SECURED=1 (0 to start the server as insecured)
SRCDS_SDR_FAKEIP=0 (1 to allow for the Steam Datagram Relay, hiding the server's IP)
SRCDS_REPLAY=0 (1 to enable replay support)
```

## Config
You can edit the config using this command:
```console
$ docker exec -it tf2-dedicated nano /home/steam/tf-dedicated/tf/cfg/server.cfg
```
Or if you want to explicitly specify a server config file, use the `SRCDS_CFG` environment variable.

If you want to learn more about configuring a TF2 server check this [documentation](https://wiki.teamfortress.com/wiki/Dedicated_server_configuration).

# Image Variants:
The `tfce` images come in three flavors, each 64-bit but designed for a specific use case.

If you require SourceMod, use `tfce:sourcemod`. If you want to run a server without any plugins, `tfce:latest` is preferred.

## `tf2:latest`
This is the defacto image. If you are unsure about what your needs are, you probably want to use this one. It is a bare-minimum TF2 dedicated server containing no 3rd party plugins.<br/>

## `tf2:metamod`
This is a specialized image. It contains the plugin environment [Metamod:Source](https://www.sourcemm.net) which can be found in the addons directory. You can find additional plugins [here](https://www.sourcemm.net/plugins).

## `tf2:sourcemod`
This is another specialized image. It contains both [Metamod:Source](https://www.sourcemm.net) and the popular server plugin [SourceMod](https://www.sourcemod.net) which can be found in the addons directory. [SourceMod](https://www.sourcemod.net) supports a wide variety of additional plugins that can be found [here](https://www.sourcemod.net/plugins.php).