If you want to run a beta release and help us test you have three installation options:

1. Centos7 RPM

We set up a repository with Centos7 RPMs for beta builds. You can add the repository to your system as follows:

 `sudo yum-config-manager --add-repo https://ftp.ripe.net/tools/rpki/validator3/beta/centos7/ripencc-rpki-beta.repo`

You may have to install 'yum-utils' first:

 `sudo yum install yum-utils`

You can then install the RPKI Validator and RPKI-RTR server:

 `sudo yum install rpki-validator`

 `sudo yum install rpki-rtr-server`


Then run and enable the services:

  `sudo systemctl enable rpki-validator-3`
  `sudo systemctl start rpki-validator-3`

  `sudo systemctl enable rpki-rtr-server`
  `sudo systemctl start rpki-rtr-server`

You can monitor the logs:
  `journalctl -f -u rpki-validator-3`
  `journalctl -f -u rpki-rtr-server`

Note we don't mean to single out Centos7, but since this is what we use internally it's what we can provide easily at this point.

2. Docker

We also set up a docker image for the rpki validator (but not the rpki-rtr-server) here:
https://hub.docker.com/r/ripencc/rpki-validator-3-docker

This an automated build based on this project:
https://github.com/RIPE-NCC/rpki-validator-3-docker

You can install this image using the following command:
`docker pull ripencc/rpki-validator-3-docker`

And if you are testing things on a laptop you may then want to do the following:
`docker run --privileged --name rpkival -p 8080:8080 -d ripencc/rpki-validator-3-docker`

3. Generic build

You can find generic beta builds here:
https://ftp.ripe.net/tools/rpki/validator3/beta/generic/

Unpack, and see the README.txt for instructions.