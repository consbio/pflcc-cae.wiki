# Server setup

## Server
* Create an EC2 T3.nano server based on Ubuntu 18.04 LTS
* Set root volume to have 8 GB of space
* Create an elastic IP and assign to that instance

## Setup accounts and directories

Create user for the application 
* `sudo adduser app --disabled-password`

## Install and build mbtileserver

* Install go 1.10 according to the installation instructions on the Golang site: https://github.com/golang/go/wiki/Ubuntu
* note: `go get` installs to ~/go` by default
* `sudo su app && cd ~`
* `mkdir go`
* `go get github.com/consbio/mbtileserver`, this installs `mbtilserver` to `~/go/bin/mbtileserver`
* edit `~/.profile`: add this line: `PATH="$HOME/go/bin:$PATH"`
* `mkdir tiles`

Copy the tiles to this directory.

As `ubuntu` user, grant `mbtileserver` ability to bind port 80:
* `sudo setcap CAP_NET_BIND_SERVICE=+eip /home/app/go/bin/mbtileserver`