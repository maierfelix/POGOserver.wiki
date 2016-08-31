### This tutorial is written assuming you have one of the Linux distro's installed. If not you can easily find proper tutorials on how to do so.

# Ubuntu/Debian
**W.i.P**
Start your Ubuntu/Debian machine and open up a terminal and use `sudo su` or `su` to get root rights.
First update your machine and the necessary packages with `apt-get update && apt-get upgrade -y && apt-get dist-upgrade -y`
Afterwards run the following command:
 `apt-get install build-essential libssl-dev openssh-server openssh-client python python-dev python-pip python3-dev python3-pip pkg-config autoconf automake libtool make g++ unzip`

Once this is done execute `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`
Once this is finished execute `apt-get install -y nodejs git`

Now exit `sudo su` by typing `exit`.

Now start cloning protobuf with the command `git clone --recursive https://github.com/google/protobuf.git`
After this is finished use `cd protobuf` and then execute `./autogen.sh && ./configure && make && make check && make install && ldconfig`

**This might take a while**

Once it's finished execute `cd ..` to head back into your home folder and then run `git clone --recursive https://github.com/maierfelix/POGOserver.git`.

Then execute `cd POGOserver` to enter the folder. Now execute `chmod +x run-linux.sh` to allow the script to be executed.

Rename the `cfg.js.example` to `cfg.js` you can do this with `cp cfg.js.example cfg.js`.

Modify the following settings with nano or another text editor.

# CentOS/RedHat

**W.i.P**