### This tutorial is written assuming you have one of the Linux distro's installed. If not you can easily find proper tutorials on how to do so.

# Ubuntu/Debian
**W.i.P**

Start your Ubuntu/Debian machine and open up a terminal and use `sudo su` or `su` to get root rights.
First update your machine and the necessary packages with:

`apt-get update && apt-get upgrade -y && apt-get dist-upgrade -y`

Afterwards run the following command:

`apt-get install -y build-essential libssl-dev openssh-server openssh-client python python-dev python-pip python3-dev python3-pip pkg-config autoconf automake libtool make g++ unzip`

Once this is done execute `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`
Once this is finished execute `apt-get install -y nodejs git`

And as last install MySQL with `apt-get install -y mysql-server mysql-client` fill in a root password once it asks for it and say yes or no to the dbconfig-common it has no impact for the future.

Install apache2 and phpmyadmin for easy access to the database and the api branch. For this execute `apt-get install apache2 phpmyadmin -y`.

After MySQL is installed execute `mysql -u root -p -e "create database pogosql";` to create the pogosql database needed for POGOserver enter the MySQL password once it asks for it.

Now start cloning protobuf with the command `git clone --recursive https://github.com/google/protobuf.git`
After this is finished use `cd protobuf` and then execute `./autogen.sh && ./configure && make && make check && make install && ldconfig`

**This might take a while**

Once it's finished execute `cd ..` to head back into your home folder and then run `git clone --recursive https://github.com/maierfelix/POGOserver.git`.

Then execute `cd POGOserver` to enter the folder. Now execute `chmod +x run-linux.sh` to allow the script to be executed.

Rename the `cfg.js.example` to `cfg.js` you can do this with `cp cfg.js.example cfg.js`.

Modify the following settings with nano or another text editor.

````js  
// MySQL credentials
  MYSQL_PORT: 3306,
  MYSQL_HOST_IP: "127.0.0.1",
  MYSQL_DB_NAME: "pogosql",
  MYSQL_USERNAME: "root",
  MYSQL_PASSWORD: "", 
````

````js
  // Used for asset download session
  DOWNLOAD_PROVIDER: "GOOGLE",
  DOWNLOAD_USERNAME: "USERNAME",
  DOWNLOAD_PASSWORD: "PASSWORD",
````

Only change `MYSQL_PORT` if you knew what you are doing and changed it yourself after you installed MySQL. Change `MYSQL_HOST_IP` when the MySQL server is running on another machine then the machine your trying to install POGOserver on.

Change `MYSQL_DB_NAME` if you wan't another name for your database to make it more clear what it is used for (ex. pogoserver) Just make certain it's the same name you used at the `CREATE DATABASE` statement earlier.

Change `MYSQL_USERNAME` if you created a separate user for the database default user is root that has access to all databases your running.

Change `MYSQL_PASSWORD` to the password you used for your root account or an alternate account. 

Add google account information so you can download the models and other information. DO NOT USE YOUR MAIN ACCOUNT FOR THIS.

Once everything is filled in save the file and start the server with `./run-linux.sh`

Your server is now up and running.

# CentOS/RedHat

**W.i.P**