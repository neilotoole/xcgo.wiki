## How to push changes to `neilotoole/xcgo`

See [docker hub](https://hub.docker.com/repository/registry-1.docker.io/neilotoole/xcgo/tags).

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

# Build and tag the local latest changes as go1.14
$ docker build . -t neilotoole/xcgo:go1.14 --no-cache
$ docker push neilotoole/xcgo:go1.14

# Set neilotoole/xcgo:go1.14 as the latest
$ docker tag neilotoole/xcgo:go1.14 neilotoole/xcgo:latest
$ docker push neilotoole/xcgo:latest
```

## Adding `brew`

For background, see the [brew docs](https://docs.brew.sh/How-to-Create-and-Maintain-a-Tap). 
In this case, we want to be able to install `neilotoole/sqlitr` via `brew`.

First, create a [new repository](https://github.com/new) `neilotoole/homebrew-sqlitr`.

Then, add the following to `.goreleaser.yml`:

```yml
brews:
  -
    homepage: "https://github.com/neilotoole/sqlitr"
    description: "sqlitr is a trivial Go/CGo SQLite CLI"
    github:
      owner: neilotoole
      name: homebrew-sqlitr
```

Push changes to git, and tag (e.g. `git tag v0.1.2 && git push origin v0.1.2`). Then execute `./goreleaser-release.sh`. This will build everything, push a release to GitHub, and push a formula `sqlitr.rb` to `neilotoole/homebrew-sqlitr`.

Then (on macOS):

```shell script
$ brew tap neilotoole/sqlitr && brew install sqlitr
$ which sqlitr    # verify you're not accidentally using the $GOPATH/bin sqlitr
/usr/local/bin/sqlitr
$ sqlitr --version
sqlitr 0.1.2  2020-03-11T11:22:48Z  7114890b5f7532143286362f6426063743fa502c
```

## Adding `scoop`

Add the following to `.goreleaser.yml`:

```yml
scoop:
  bucket:
    owner: neilotoole
    name: sqlitr
  homepage: "https://github.com/neilotoole/sqlitr"
  description: "sqlitr is a trivial Go/CGo SQLite CLI"
```

As above with `brew`, push to git, tag, and `./goreleaser-release.sh`. This will add `sqlitr.json` to `neilotole/sqlitr`.

Then (on Windows):

```shell script
$ scoop bucket add sqlitr https://github.com/neilotoole/sqlitr
$ scoop install sqlitr
```

## Adding `snap`

Publishing a `snap` is a PITA, no question about it.

For background, see [this](https://snapcraft.io/docs/go-applications). To publish, you'll need a `snapcraft` login file, for which you'll need a `snapcraft.io` / `Ubuntu One` account. See the previous link to set up your account. 

### Export `snapcraft` Login File
You'll need  need the `snapcraft` binary initially (you won't need it later once you've generated the login file). On macOS, you can just do `brew install snapcraft`. If you're on Ubuntu, `snapcraft` might already be installed, otherwise see the `snapcraft` docs on how to install it. If you're on Windows or some Linux distros, there might be no easy way to install `snapcraft`. In which case, `xcgo` to the rescue.


#### With `snapcraft` already installed (typically macOS or Ubuntu)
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

#### Via `xcgo`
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
