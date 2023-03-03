# How to compile and run ForgedCore in Ubuntu Server 22.04 (Linux)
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
## Compiling
Now you need to compile the BNetServer and WorldServer executables for Ubuntu systems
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

***Work in progress
- Database
- Conf files
- Networking
- Client configuration

