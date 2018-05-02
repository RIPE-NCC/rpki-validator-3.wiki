## Build Pipeline and version

For the moment this project is still in beta state. I.e. we have not done any release yet that we consider production ready.

We version our releases as follows: 3.X-$buildnumber

So, we actually create new versions of the software for every build of the master branch. We have a development RPM repository (which contains the latest build only) that we use for testing in our internal systems.

Once we are satisfied with a build we promote it to beta state. We do not rebuild the software, this is the same binary and buildnumber as above. Beta versions are available for testing - see below.

When we feel confident with a beta release we will promote it to production state. Again, we will not rebuild the software but just promote the same binary to production. We will also bump the minor release number and commit our code to maven central for people who depend on our java libraries at this point.


## Public Beta Builds

### Centos7 RPMs

We set up a repository with Centos7 RPMs for beta builds. You can add the repository to your system as follows:

 `sudo yum-config-manager --add-repo https://ftp.ripe.net/tools/rpki/validator3/beta/centos7/ripencc-rpki-beta.repo`

You may have to install 'yum-utils' first:

 `sudo yum install yum-utils`

You can then install the RPKI Validator and RPKI-RTR server:

 `sudo yum install rpki-validator`

 `sudo yum install rpki-rtr-server`

Note we don't mean to single out Centos7, but since this is what we use internally it's what we can provide easily at this point.

### Docker

We also set up a docker image here:
https://hub.docker.com/r/ripencc/rpki-validator-3-docker

This an automated build based on this project:
https://github.com/RIPE-NCC/rpki-validator-3-docker

### Generic Builds

You can find generic beta builds here:
https://ftp.ripe.net/tools/rpki/validator3/beta/generic/


### Running the RPKI Validator

At RIPE NCC we are hard at work on the RIPE NCC RPKI Valdator 3. It is not quite ready for a public release yet, but if you want to help us beta test, keep reading! Please let me know what you think at tim_at_ripe.net, or just create an issue here.

The easiest way to get started is by installing RPM on a RH/Centos 7 test system as described above. After installing you will still need to run the following commands to enable and start the validator:

  `sudo systemctl enable rpki-validator-3`

  `sudo systemctl start rpki-validator-3`

You can monitor logs using:

  `journalctl -f -u rpki-validator-3`

Note that if you update the RPM it will try to restart the validator if it's found to be running.

The validator has a UI, accessible here:
http://localhost:8080/

Alternatively you can explore the REST API here:
http://localhost:8080/swagger-ui.html#/.

By default the validator will have TAs installed for AFRINIC, APNIC, LACNIC, RIPE NCC, but not ARIN. You can add ARIN's TAL (or any other) by uploading files through the API [here](http://localhost:8080/swagger-ui.html#!/trust45anchor45controller/addUsingPOST).


### Running the RTR Server

The RPKI-RTR is a separate component that allows your routers to get Validated ROA Prefixes. We do not have a docker container for this yet, but you can install the 'rpki-rtr-server' from the Centos7 beta repository and enable it:

  `sudo systemctl enable rpki-rtr-server`
  `sudo systemctl start rpki-rtr-server`

And watch logs here:
  `journalctl -f -u rpki-rtr-server`

Alternatively you can install the generic .tar.gz build from https://ftp.ripe.net/tools/rpki/validator3/beta/generic/

Reasoning to use a separate RPM and daemon for this component:
* You may not need to run it, if you'd rather use .csv or .json
* If you do use it, you may want to run multiple instances for redundancy. The RPKI-RTR-Server keeps state if the validator is unavailable

We are still debugging an issue w.r.t. BGPSec router keys. The public RIR repositories do not contain BGPSec router keys, so this is unlikely to cause production issues. That said, you can add BGPSec router keys to the validator if you import a so-called SLURM file containing your filters and assertions, see here:
https://datatracker.ietf.org/doc/draft-ietf-sidr-slurm/
