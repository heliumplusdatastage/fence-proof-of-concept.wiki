```
//
// Pseudo-script for installing https://github.com/uc-cdis/gen3-fuse
//

// Ubuntu 18.04 LTS 

# apt update; apt -y upgrade
# groupadd gen3fuse
# useradd -s /bin/bash -m -g gen3fuse gen3fuse

/// # snap install go // version 1.12.1 / go1.12 (released 2019/02/25) -- gives some warning about sandbox. maybe try the old way...
# apt install golang-go // version 1.10~4ubuntu1

# su - gen3fuse

$ echo 'export GOPATH=$HOME/go' >> ~/.bashrc 
$ echo 'export PATH=${PATH}:${GOPATH}/bin' >> ~/.bashrc 
$ source ~/.bashrc 

$ mkdir ~/go
$ cd ~/go

// test go command with prebuilt binary
$ go get github.com/golang/example/hello
$ hello
// this works

$ cd src

$ git clone https://github.com/uc-cdis/gen3-fuse.git
$ cd gen3-fuse/
$ ./build.sh

$ go build tests/mock_wts_server.go
```