## Build Pipeline and version

For the moment this project is still in beta state. I.e. we have not done any release yet that we consider production ready. But.. we are making good progress!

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

The validator has a basic UI, accessible here:
http://localhost:8080/

The UI is still incomplete, and may be broken in places - this is still a beta release. But we are working hard and will have new versions available every week or so.

Alternatively you can explore the REST API here:
http://localhost:8080/swagger-ui.html#/.

By default the validator will have TAs installed for AFRINIC, APNIC, LACNIC, RIPE NCC, but not ARIN. You can add ARIN's TAL (or any other) by uploading files through the API [here](http://localhost:8080/swagger-ui.html#!/trust45anchor45controller/addUsingPOST).

You can then download the validated ROAs as [export.csv](http://localhost:8080/export.csv) or [export.json](http://localhost:8080/export.json). The format of these files is the same as the format used in the RIPE NCC RPKI Validator 2.x. Note, however, that these files will be empty until validation for each Trust Anchors has been completed. Validation for a Trust Anchor is considered completed once all the repositories found in the hierarchy have been tried - in other words if a delegated CA is unavailable the validator will report 'ready' only once it has been tried. Subsequent validation runs will re-try these repositories automatically.

If you want to see a full list of all validated Trust Anchors, and all RPKI objects found, you can look [here](http://localhost:8080/rpki-objects/), if you're only interested in ROAs look [here](http://localhost:8080/roas/validated) instead.

We are currently still working (or planning work) on the following:
* Local exceptions (SLURM) - planned for March
* BGP / announcement preview (see the effect of ROAs on routes)
* CLI - planned, but no ETA - please let me know if you want to help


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

We are still debugging an issue w.r.t. deltas. And we are working on making sure the server downgrades to version 0 (from 1) when needed.