**This is still a W.i.P**

### Nodejs and NPM

To install POGOserver on Windows you first are required to install nodejs. Download nodejs from the official site: https://nodejs.org/en/download/current/ download either the x86 or x64 version if you aren't certain which one you need download the x86 version. It does not matter if you pick the .msi or .exe one. Execute the file you have downloaded and follow the download instructions. Basically next next next next.
Just make certain the below is all selected for install (default it is)
![](http://i.imgur.com/nOCfDPx.png)

### XAMPP
MySQL will be changed to using XAMPP since we will be needing a webserver as well. Will later add how to do this.

### Protobuf
**The google protobuf isn't tested yet and I am not certain if you need it fully. If anyone can assist with it that would be great.**
Follow the official README/setup to get google protobuf: https://github.com/google/protobuf/blob/master/cmake/README.md


### POGOserver

Now download the official POGOserver source zip from maierfelix.
![](http://i.imgur.com/fQcmZCW.png)

Extract the downloaded zip with your preferred extractor (Default Windows extractor, WinRar, 7-Zip, etc...)

Copy and rename the `cfg.js.example` to `cfg.js` and place it in the same folder.

Best way to modify the `cfg.js` is by using notepad++ https://notepad-plus-plus.org/

Modify the following section:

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

Once this is all ready go the the folder your POGOserver is placed. First run the `install-windows.bat` and wait for this to finish and succeed. Once this is done you can run the `run-windows.bat`.

Suggested way to run the .bat files is as followed:

Hold `Shift` and right click into the folder. Then Click `Open command window here`
![](http://i.imgur.com/RyWPcxd.png)

Type `install-windows.bat` if you type in `inst` and press the tab key on your keyboard it automatically fills the rest in then wait for it to finish and succeed. Afterwards do the same with `run-windows.bat`

You're server should be up and running then.