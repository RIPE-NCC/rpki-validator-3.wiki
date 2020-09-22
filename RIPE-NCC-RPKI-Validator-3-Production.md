# The production releases

We provide the following packages for installation:

* [CentOS RPM](#CentOS-7)
* [Debian package](#Debian-package)
* [Docker image](#Docker-image)
* [Generic build](#Generic-build)

## CentOS 7

We set up a repository with CentOS 7 RPMs for Prod builds. You can add the repository to your system as follows:

```
sudo yum-config-manager --add-repo https://ftp.ripe.net/tools/rpki/validator3/prod/centos7/ripencc-rpki-prod.repo
```

You may have to install 'yum-utils' first:

```
sudo yum install yum-utils
```

You can then install:

RPKI Validator:
```
sudo yum install rpki-validator
```
RPKI-RTR server:
```
sudo yum install rpki-rtr-server
```

Then run and enable the services:
```
sudo systemctl enable rpki-validator-3 
sudo systemctl start rpki-validator-3
```
```
sudo systemctl enable rpki-rtr-server 
sudo systemctl start rpki-rtr-server
```

You can monitor the logs: 
```
journalctl -f -u rpki-validator-3 
journalctl -f -u rpki-rtr-server
```

By default the validator and rtr server will only listen on localhost. If you want to allow remote connections, adjust `server.address` in `/etc/rpki-validator-3/application.properties` and `server.address` and `rtr.server.address` in `/etc/rpki-rtr-server/application.properties`

If you want to allow connections from **all** hosts you can edit this in one step using sed:
```
sudo sed -i 's/\(server.address\)=localhost/\1=0.0.0.0/g' /etc/rpki-validator-3/application.properties
sudo sed -i 's/\(.*\)\.address=localhost/\1.address=0.0.0.0/g' /etc/rpki-rtr-server/application.properties
```

## Debian package

The Debian packages for rpki-validator and rpki-rtr-server can be found here: https://ftp.ripe.net/ripe/tools/rpki/validator3/prod/deb/

Download the suitable package and proceed with the installation.

RPKI Validator:
```
sudo apt install ./rpki-validator-3-latest.deb
```
RPKI-RTR server:
```
sudo apt install ./rpki-rtr-server-latest.deb
```

Then run and enable the services:
```
sudo systemctl enable rpki-validator-3 
sudo systemctl start rpki-validator-3
```
```
sudo systemctl enable rpki-rtr-server 
sudo systemctl start rpki-rtr-server
```

You can monitor the logs: 
```
journalctl -f -u rpki-validator-3 
journalctl -f -u rpki-rtr-server
```

By default the validator and rtr server will only listen on localhost. If you want to allow remote connections, adjust `server.address` in `/etc/rpki-validator-3/application.properties` and `server.address` and `rtr.server.address` in `/etc/rpki-rtr-server/application.properties`

If you want to allow connections from **all** hosts you can edit this in one step using sed:
```
sudo sed -i 's/\(server.address\)=localhost/\1=0.0.0.0/g' /etc/rpki-validator-3/application.properties
sudo sed -i 's/\(.*\)\.address=localhost/\1.address=0.0.0.0/g' /etc/rpki-rtr-server/application.properties
```

## Docker image

Information on the docker image for the validator is available at the repository for the [ripencc/rpki-validator-3 image](https://hub.docker.com/r/ripencc/rpki-validator-3).
The image for the rtr server is [ripencc/rpki-rtr-server](https://hub.docker.com/r/ripencc/rpki-rtr-server).

## Generic build

You can find generic production builds here: https://ftp.ripe.net/tools/rpki/validator3/prod/generic/

Unpack, and read [here](https://github.com/RIPE-NCC/rpki-validator-3/wiki/Running-the-generic-builds) about running the generic build.