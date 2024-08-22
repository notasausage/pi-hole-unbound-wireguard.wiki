> [Scrypted](https://www.scrypted.app/) is a high performance home video integration platform. While [Homebridge](https://homebridge.io/) can be used to add non-HomeKit enabled cameras to your Home, Scrypted provides much better support and have very low latency.

## Installing Docker and Scrypted

If your Raspberry Pi is also running Homebridge, it's important to install Scrypted through a Docker instance to separate the dependencies between the two services. Otherwise you can stick with the standard [Local Installation instructions](https://github.com/koush/scrypted/wiki/Installation:-Linux).

### Run the Docker Compose Script

The following will download all the dependencies required, including Docker (which can be optionally skipped) and the `docker-compose.yml`, and then install Scrypted as a service.

First we create a directory for the Scrypted install file:

```shell
mkdir -p ~/.scrypted
```

Then we fetch the install file from the Scrypted repo:

```shell
curl -s https://raw.githubusercontent.com/koush/scrypted/main/docker/install-scrypted-docker-compose.sh > ~/.scrypted/install-scrypted-docker-compose.sh
```

And finally we run the Scrypted install script:

```shell
sudo SERVICE_USER=$USER bash ~/.scrypted/install-scrypted-docker-compose.sh
```

There will be a prompt to install Docker, which you'll need to do if your Pi is also running Homebridge. During installation, there will be another prompt to edit `docker-compose.yml` to add external storage for Scrypted NVR (only necessary if you plan on paying for the NVR recording option, and can be setup later).

The rest of the setup process will take some time (45 minutes on my Raspberry Pi 4), but you'll be able to see the progress on the console.

<img src="https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/scrypted-docker-setup.png" alt="Scrypted Install Script" width="600">

### Verify Scrypted Docker Container

To ensure that both the `watchtower` and `scrypted` Docker containers were successfully created, run the following command:

```shell
docker ps -a
```

Which will display all Docker containers and their status. If neither container is shown (which can happen if there is a timeout during the Scrypted install process), you can retry the install script:

```shell
sudo SERVICE_USER=$USER bash ~/.scrypted/install-scrypted-docker-compose.sh
```

You'll be asked to install Docker again, which you can skip, and will then download and setup the `watchtower` and `scrypted` containers again.

### Helpful Docker Commands

Though you shouldn't need to, Docker includes several commands to handle itself and its containers. To restart your Scrypted container for any reason, just run:

```shell
docker restart scrypted
```

You can also use the `stop` and `start` parameters if necessary. To update Docker and force a refresh of the system, run:

```shell
docker compose pull
docker compose up -d
```

## Completing Setup Using the Web Interface

Once setup is complete, visit the Scrypted web interface to create a user account at https://192.168.1.4:10443 (where the IP address is that of the Raspberry Pi on your network). Ignore the security warning since an SSL certificate is not installed.

![Scrypted User Account](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/scrypted-create-user.png)

Continue to the Scrypted Management Console to install plugins, create automations, and more.

![Scrypted Setup Complete](https://github.com/notasausage/pi-hole-unbound-wireguard/raw/new-wiki/screenshots/scrypted-management-console.png)
