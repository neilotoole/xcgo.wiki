Publishing a `snap` can be a PITA, no question about it.

For background, see [this](https://snapcraft.io/docs/go-applications). To publish, you'll need a `snapcraft` login file, for which you'll need a `snapcraft.io` / `Ubuntu One` account. See the previous link to set up your account. 

## Export `snapcraft` Login File
You'll need  need the `snapcraft` binary initially (you won't need it later once you've generated the login file). On macOS, you can just do `brew install snapcraft`. If you're on Ubuntu, `snapcraft` might already be installed, otherwise see the `snapcraft` docs on how to install it. If you're on Windows or some Linux distros, there might be no easy way to install `snapcraft`. In which case, `xcgo` to the rescue.


### With `snapcraft` already installed (typically macOS or Ubuntu)
On your local dev machine, you'll run something like this:

```shell script
$ snapcraft export-login ~/.snapcraft.login
Enter your Ubuntu One e-mail address and password.
If you do not have an Ubuntu One account, you can create one at https://snapcraft.io/account
Email: neilotoole@apache.org
Password:

Login successfully exported to '/Users/neilotoole/.snapcraft.login'. This can now be used with [...]
```
You should now have a file `.snapcraft.login` in your home dir.

### Via `xcgo`
Use the `xcgo` image to export the `snapcraft` login file to your host system.

```shell script
# Touch the local file that xcgo will write to, and then we'll mount that
# empty file to the xcgo container
$ touch ~/.snapcraft.login
$ docker run -it -v "${HOME}/.snapcraft.login:/.snapcraft.login" neilotoole/xcgo:latest zsh

# You're now in the xcgo container, run snapcraft to export the login
~ # snapcraft export-login /.snapcraft.login
Enter your Ubuntu One e-mail address and password.
If you do not have an Ubuntu One account, you can create one at https://snapcraft.io/account
Email: neilotoole@apache.org
Password:

We strongly recommend enabling multi-factor authentication: https://help.ubuntu.com/community/SSO/FAQs/2FA

Login successfully exported to '/.snapcraft.login'. This can now be used with [...]
```
Exit out of that container, and you should now have a file `.snapcraft.login` in your home dir.

## Goreleaser

Add the following to `.goreleaser.yml`:

```yaml
snapcrafts:
    builds:
      - build_linux
    name: sqlitr
    summary: "Trivial SQLite query tool to demonstrate neilotoole/xcgo"
    description: |
      sqlitr is a trivial query tool for SQLite. It was created as a demonstration for neilotoole/xcgo, which is a Go cross-compiling docker builder image.
    grade: stable
    confinement: strict
    publish: true
    license: MIT
    base: core18
    apps:
      sqlitr:
        plugs: ["home", "network"]
```

Then, publish the `snap` using `goreleaser` and the `neilotoole/xcgo` image:

```shell script
docker run --rm --privileged \
-v $(pwd):/go/src/github.com/neilotoole/sqlitr \
-v /var/run/docker.sock:/var/run/docker.sock \
-v "${HOME}/.snapcraft.login":/.snapcraft.login \
-w /go/src/github.com/neilotoole/sqlitr \
neilotoole/xcgo:latest goreleaser --rm-dist
```


## Test the `snap`

On a Linux host with `snap` available:

```shell script
$ snap install sqlitr
$ sqlitr --version
```