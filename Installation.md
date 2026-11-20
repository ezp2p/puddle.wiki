# Puddle at Home

The easiest way to run Puddle is on any machine in your home.

You run Puddle on one of your computers, preferably one that's always turned on, and all other clients like your phone or other computers will connect back to it.

Running Puddle is as easy as running the client.

# Puddle on a Server

Running Puddle on a server is rather easy with Docker, but there's some oddities that you might not expect. So here's the process:

* Start Puddle in Docker
* Run an init command to initialize the Puddle
* Run a pair command to add your first device
* If you don't have a terminal, run an accept command to approve the first device

Grab our Docker image from [here](https://github.com/ezp2p/puddle/pkgs/container/puddle). We have our [Docker Compose](https://github.com/ezp2p/puddle/blob/main/compose.yaml) file to help you get started.

Once the container is running, execute the init command to get your recovery phrase and build your profile:

```
docker compose exec puddle puddled --init
```

Copy down your recovery phrase. You now have a Puddle running on Docker.

Next you need to add your desktop client. When your Desktop client opens for the first time, it will ask if you want to run Puddle on your computer or connect to a remote Puddle; select the later.

On your Puddle container, run the pair command:

```
docker compose exec puddle puddled --pair
```

It will provide a URL to add to your Puddle client. Put that in, then return back to the terminal and hit accept. If you don't have an interactive terminal, you can run the accept code:

```
docker compose exec puddle puddled --accept 123456
```

