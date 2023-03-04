# Prerequisites
First of all you need to clone the repository, preferably with your own fork:
```
git clone git@github.com:ForgedWoW/ForgedCore.git $HOME/forgedcore
```

Install the .NET SDK, a detailed guide based on your Ubuntu version can be found in: https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu

Add the microsoft package signing keys:
```
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
```

Install the apt package:
```
sudo apt update && sudo apt install -y dotnet-sdk-7.0
```

Install the runtime:
```
sudo apt install -y dotnet-runtime-7.0
```

Install MariaDB (or MySQL if you prefer):
```
sudo apt install -y mariadb-server mariadb-client libmariadb-dev libmariadb-dev-compat
```

# Compiling
Now you need to compile the BNetServer and WorldServer executables for Ubuntu systems.

First compile BNetServer:
```
cd $HOME/forgedcore/Source/BNetServer
dotnet build --runtime ubuntu.22.04-x64 --output $HOME/forgedserver --no-self-contained
```
(you can choose any folder as output for the executables but my suggestion is to have them outside of the repository folder)

The same is done with WorldServer:
```
cd $HOME/forgedcore/Source/WorldServer
dotnet build --runtime ubuntu.22.04-x64 --output $HOME/forgedserver --no-self-contained
```
(After compiling it's recommended to read TrinityCore's guide since the following steps are similar: https://www.trinitycore.info/en/install/Server-Setup)

# Database
Download the latest full database from TrinityCore: https://github.com/TrinityCore/TrinityCore/releases

To create the 4 databases auth, characters, world and hotfixes you can execute TC Create script: https://github.com/TrinityCore/TrinityCore/blob/master/sql/create/create_mysql.sql

Download the script in your server, for example in $HOME/extras, to run it you have to login in MySQL (MariaDB) with:
```
mysql -u root -p
```
When it asks the password, the default password is blank (empty password). If you change your password write it down in a secure place.

Once logged as root, execute the script:
```
mysql> source $HOME/extras/create_mysql.sql;
```
This will create the databases, and you can view them with a SQL Client like [DBeaver](https://dbeaver.io/) (recommended) or [HeidiSQL](https://www.heidisql.com/), if you view it from another computer configure SSH conection to the database.


# Server Setup
It is needed to extract certain files from the World of Warcraft client. You will need to match the client version indicated in the [Readme](https://github.com/ForgedWoW/ForgedCore). 
The client it's not provided and the optimal way to get it is from [Battle.net](https://www.battle.net). 
The extractors are the same as TrinityCore, and sometimes the extracted data can be found in [TC Arctium](https://tc.arctium.io/master/). You can place the extracted (or downloaded) data in $HOME/forgedserver/Data.

After that, go to $HOME/forgedserver where your compiled executables are and duplicate `bnetserver.conf.dist` and `worldserver.conf.dist` and remove the .dist extension so they have the names:
- BNetServer.conf
- WorldServer.conf

In BNetServer.conf configure the auth database username and password (default is "trinity" for both, recommended to change them), and if you plan to open your server to the public configure the IP addresses:
- LoginREST.ExternalAddress=Your Server's Public IP
- LoginREST.LocalAddress=Your Server's Private IP

In WorldServer.conf configure the path of your Data folder relative to the executable.
- DataDir = "./Data"

Also in lines 49 to 75 there is the databases credentials for all databases, the same as you did for auth db in BNetServer.

# Networking
If you decided to open your server to the public you need to enter your router's configuration and forward these ports to your server's local IP:
- 1119
- 8081
- 8085
- 8086

Open the `auth` database and find the `realmlist` table. You need to edit the `address` field according to your needs:
- LAN IP (192.168.x.x) - If you are running the server on a different computer from where you run WoW, but all the computers involved are on the same network (router) use that computer's Local Area Network IP.
- External IP – If you want other people to connect to your server, use your external IP. Visit [What Is My IP](http://www.whatismyip.com/) to find your external IP address.

# Client Configuration
Go to your WoW client folder, and find `_retail_/WTF/Config.wtf`, open and update the `SET portal 'US'` field with:
- SET portal 'yourserversIP'

You also need a custom launcher called Arctium that can be found in [Arctium WoW Launcher](https://arctium.io/wow).

Lastly you have to give permissions to your server's folder:
```
sudo chmod 777 $HOME/forgedserver
```

Now you can run the executables:
```
cd $HOME/forgedserver
./BNetServer
```
And in another terminal:
```
cd $HOME/forgedserver
./WorldServer
```

# Account
To create your account type in WorldServer:
```
bnetaccount create
```
Example: bnetaccount create test@test test

To set your account level:
```
account set gmlevel <user#realm> 3 -1
```

Example: account set gmlevel 1#1 3 -1

