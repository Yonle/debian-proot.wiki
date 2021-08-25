
Welcome to the alpine-proot wiki!
Here you will find some how-to do a thing in Debian-proot.

For more information related to alpine linux, Please check https://wiki.debianlinux.org. 

## Script Usage
```
./main.sh -h
Usage: su [options] [-] [username [args]]

Options:
  -c, --command COMMAND         pass COMMAND to the invoked shell
  -h, --help                    display this help message and exit
  -, -l, --login                make the shell a login shell
  -m, -p,
  --preserve-environment        do not reset environment variables, and
                                keep the same shell
  -s, --shell SHELL             use SHELL instead of the default in passwd

If no username is given, assume root.
```
### Login
```bash
./main.sh
```
Or
```
./main.sh [username]
```
## Requirement for Installation
* Atleast [PRoot](https://proot-me.github.io) v5+ is installed in your host
* Atleast [Bash](https://www.gnu.org/software/bash/) 5.x installed
* Atleast [libcurl](https://curl.se/libcurl/) is installed.
* A working Internet Connection

## Beginner Installation
Make sure that [bash](https://www.gnu.org/software/bash), [curl](https://curl.se), and [PRoot](https://proot-me.github.io) is installed at your host (Main session). Working Network connection is required in order to download Debian Container.

[PulseAudio](https://en.wikipedia.org/wiki/PulseAudio) may required in your host if you want Sound Support. 

### Installing debian-proot
```bash
curl -Lo debian-proot.sh git.io/debian-proot.sh

chmod +x debian-proot.sh
```

### Launching debian-proot
```bash
./debian-proot.sh
```

### Reinstalling debian-proot
```bash
rm -rf $HOME/.debian_container
./debian-proot.sh
```

## Need help ?
Our community is ready to help you out. You may check the community at [here](https://github.com/Yonle/debian-proot/wiki/Community)