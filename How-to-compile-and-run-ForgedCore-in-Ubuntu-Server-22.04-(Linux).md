## Prerequisites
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

## Compiling
Now you need to compile the BNetServer and WorldServer executables for Ubuntu systems.

First compile BNetServer:
```
cd $HOME/forgedcore/Source/BNetServer
dotnet build --runtime ubuntu.22.04-x64 --output $HOME/forgedserver
```
(you can choose any folder as output for the executables but my suggestion is to have them outside of the repository folder)

The same is done with WorldServer:
```
cd $HOME/forgedcore/Source/WorldServer
dotnet build --runtime ubuntu.22.04-x64 --output $HOME/forgedserver
```
(After compiling it's recommended to read TrinityCore's guide since the following steps are similar: https://www.trinitycore.info/en/install/Server-Setup)

## Database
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


## Server Setup

**Work in progress
- Conf files
- Networking
- Client configuration

