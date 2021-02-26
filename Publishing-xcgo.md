## Overview
Steps to update `xcgo`:
- Merge changes to the github repo
- Tag the docker build with a version (e.g. `neilotoole/xcgo:go1.14`)
- Push that tag to docker hub.
- Tag that version as `neilotoole/xcgo:latest`.
- Push that tag to docker hub.


## Detail

The `xcgo` images are published to [docker hub](https://hub.docker.com/repository/registry-1.docker.io/neilotoole/xcgo/tags).

From the `xcgo` dir, verify that you can build a docker image locally:

```shell script
$ docker build . -t neilotoole/xcgo:latest --no-cache
$ docker run -it neilotoole/xcgo:latest go version  # verify that you have the desired go version:                                                                                                      
go version go1.14 linux/amd64
```

Now push your local changes:

```shell script
# Verify that you really want to add these changes
$ git status 

# After you've checked git status, and you're really sure
$ git add .
$ git commit -m "message"
$ git push

# At this point, open a pull request to merge your changes into master

# After your changes are merged into master...
# Note: The following assumes that go1.14 is still the latest and greatest

# Tag git master
$ git tag go1.14 && git push origin go1.14

# Build and tag the local latest changes as go1.14
$ docker build . -t neilotoole/xcgo:go1.14 --no-cache
$ docker push neilotoole/xcgo:go1.14

# Set neilotoole/xcgo:go1.14 as the latest
$ docker tag neilotoole/xcgo:go1.14 neilotoole/xcgo:latest
$ docker push neilotoole/xcgo:latest
```
