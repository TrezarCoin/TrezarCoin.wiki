# Trezarcoin ElextrumX Server Guide 

For this guide I used: 
* Centos 7
* Trezarcoin 1.2 
* Python3.6 

**_This guide assumes you are running a full node already_**

-----------------------------------
**ATTENTION**

You **must** have `txindex=1` in your coin daemon config file

-----------------------------------


_I also assume you have another user **besides** root, for this guide I use the user **“electrumx”**_


##### Table of Contents  
* [Intro](#Trezarcoin-ElextrumX-Server-Guide)   
* [Firewalld+Fail2Ban](#install-firewalld--fail2ban)   
           - [Configure fail2ban](#configure-fail2ban)  
           - [Start up fail2ban using systemctl](#start-up-fail2ban-using-systemctl)  
* [ElectrumX Server](#electrumx-server)   
           - [Dependencies](#dependencies)   
           - [Install ElectrumX server](#Install-ElectrumX-server)   
           - [Make a db folder for your ElectrumX server](#make-a-db-folder-for-your-electrumx-server)   
           - [Create an SSL Certificate for ElectrumX to use](#create-an-ssl-certificate-for-electrumx-to-use)     
           - [Create a Banner file for ElectrumX server](#create-a-banner-file-for-electrumx-server)   
           - [Create ElectrumX config file](#create-electrumx-config-file)   
           - [Setup Systemd file for ElectrumX server](##setup-systemd-file-for-electrumx-server)   
           - [Reload the systemctl daemon](#reload-the-systemctl-daemon)   
           - [Start the electrumx service you created](#start-the-electrumx-service-you-created)   
           - [Enable autostart on boot for electrumx service](#enable-autostart-on-boot-for-electrumx-service)   
           - [Check that everything is running OK](#check-that-everything-is-running-ok)  
           - [Open Ports for Electrum-X Server](#open-ports-for-electrum-x-server)  

for more information on ElectrumX please see the official documentation here: 
https://electrumx.readthedocs.io/en/latest/




## Install Firewalld + Fail2Ban
```
yum -y install epel-release
yum -y install firewalld fail2ban-firewalld
```

### Configure fail2ban
The configuration files for fail2ban are stored in `/etc/fail2ban/`. In order to avoid problems when updating fail2ban, lets add our local changes to a jail_ssh.local file located in that directory. Open a new text file `/etc/fail2ban/jail_ssh.local` using an editor you are comfortable with.


```
sudo vi /etc/fail2ban/jail_ssh.local
```


Paste the following two lines into the file and save it.
```
[sshd]
enabled = true
```
### Start up fail2ban using systemctl

```
sudo systemctl start fail2ban.service
sudo systemctl enable fail2ban.service
```


## ElectrumX Server 

Start by grabbing the source files from git
```
cd /usr/src
git clone https://github.com/kyuupichan/electrumx.git
cd electrumx
```

### Dependencies 
Run the following commands to install Python3.6 and other dependencies 
```
sudo yum -y update
sudo yum -y install yum-utils
sudo yum -y groupinstall development
sudo yum install -y https://centos7.iuscommunity.org/ius-release.rpm
sudo yum -y install python36u python36u-devel leveldb-devel python36u-pip python36u-setuptools
sudo pip3.6 install --upgrade pip
sudo pip3.6 install plyvel
```
### Install ElectrumX server
```
sudo python3.6 setup.py install
```

### Make a db folder for your ElectrumX server

```
mkdir -p /home/electrumx/.electrumx/db
```

### Create an SSL Certificate for ElectrumX to use

```
openssl genrsa -des3 -passout pass:x -out server.pass.key 2048
openssl rsa -passin pass:x -in server.pass.key -out /home/electrumx/.electrumx/server.key
rm server.pass.key
```
**Don’t** set a password in the next step !
```
openssl req -new -key /home/electrumx/.electrumx/server.key -out /home/electrumx/.electrumx/server.csr
openssl x509 -req -days 1825 -in /home/electrumx/.electrumx/server.csr -signkey /home/electrumx/.electrumx/server.key -out /home/electrumx/.electrumx/server.crt

```

### Create a Banner file for ElectrumX server

Edit the below and then paste into your console/terminal, (adjust as needed) :
```
cat << EOT > /home/electrumx/.electrumx/banner_file.txt
**** Trezarcoin.Network - Hosted for the community ****
Trezarcoin Version: \$DAEMON_VERSION
Trezarcoin Subversion: \$DAEMON_SUBVERSION
ElectrumX Server Version: \$SERVER_VERSION
ElectrumX Server Subversion: \$SERVER_SUBVERSION
EOT

```

### Create ElectrumX config file

Create the following file and be sure to edit the below info with your own details.

DAEMON_URL = make sure you put your own rpc username/password

DONATION_ADDRESS = make sure you put your own donation addresss

REPORT_HOST = the public domain name you’re going to use (eg. ElectrumX.Trezarcoin.com)

```
cat << EOT > /home/electrumx/.electrumx/electrumx.conf
COIN = Trezarcoin
DB_DIRECTORY = /home/electrumx/.electrumx/db
DAEMON_URL = http://YourTrezarcoinRPCUser:YourTrezarcoinRPCPassword@127.0.0.1
NET = mainnet
DB_ENGINE = leveldb
HOST = 
TCP_PORT = 50001
SSL_PORT = 50002
SSL_CERTFILE=/home/electrumx/.electrumx/server.crt
SSL_KEYFILE=/home/electrumx/.electrumx/server.key
BANNER_FILE = /home/electrumx/.electrumx/banner_file.txt
DONATION_ADDRESS = YourDonationAddressHere
REPORT_HOST = ElectrumX.YourDomainName.com
EOT
```

### Setup Systemd file for ElectrumX server

Create the following file:
```
sudo bash -c " cat << EOT > /etc/systemd/system/electrumx.service
[Unit]
Description=Electrumx
After=network.target
[Service]
User=electrumx
Group=electrumx
EnvironmentFile=/home/electrumx/.electrumx/electrumx.conf
ExecStart=/usr/bin/electrumx_server.py
LimitNOFILE=8192
TimeoutStopSec=30min
[Install]
WantedBy=multi-user.target
EOT"
```

### Reload the systemctl daemon
```
sudo systemctl daemon-reload
```

### Start the electrumx service you created
```
sudo systemctl start electrumx.service
```

### Enable autostart on boot for electrumx service
```
sudo systemctl enable electrumx.service
```

### Check that everything is running OK
```
sudo systemctl status electrumx.service
sudo journalctl -u electrumx -f
```


### Open Ports for Electrum-X Server
```
sudo firewall-cmd --zone=public --add-port=50001/tcp --permanent
sudo firewall-cmd --zone=public --add-port=50002/tcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

