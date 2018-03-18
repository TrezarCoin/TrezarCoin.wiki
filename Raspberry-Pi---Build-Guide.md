Trezarcoin 

Raspberry Pi 3 model B

Build guide v1.0 

AcidD


# 1 – Updating your rPi3 + initial dependency installation

Start by either connecting to your rPi3 via SSH or open your Terminal App if you’re working directly on your rPi3. 

For this guide we are using Raspbian 9 (stretch)
We can verify our version with the below command:


`pi@rpi:~ $ cat /etc/os-release`

`PRETTY_NAME="Raspbian GNU/Linux 9 (stretch)"`

`NAME="Raspbian GNU/Linux"`

`VERSION_ID="9"`

`VERSION="9 (stretch)"`

`ID=raspbian`

`ID_LIKE=debian`

`HOME_URL="http://www.raspbian.org/"`

`SUPPORT_URL="http://www.raspbian.org/RaspbianForums"`

`BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"`

The above output shows we are running Raspbian 9 (stretch)

Next, we start with a basic upgrade of what we currently have installed on the rPi3

`sudo apt-get update `

`sudo apt-get upgrade `

# Building OpenSSL from source

At time of writing, Raspbian (stretch) comes with openssl 1.1.0f
We need 1.0.X,  so we need to use the backports and compile ourselves since the Debian version for jessie was compiled for ARMv6 and we need ARMv7 for our rPi3.

## 2.1 – Remove current version of OpenSSL

`sudo apt-get remove openssl`

`sudo apt-get remove libssl-dev`


## 2.2 – Add jessie-backports sources

The below command adds the keys needed for the Debian jessie-backports.

`sudo apt-get -y install dirmngr`

`sudo apt-get -y install debian-keyring debian-archive-keyring`

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8B48AD6246925553`

We also need to add the jessie-backports sources "deb-src" to our apt sources list so we can retrieve the source code.


`echo "deb-src http://ftp.debian.org/debian jessie-backports main" | sudo tee /etc/apt/sources.list.d/jessie-backports.list`


Now we can run the below command to update our lists.

`sudo apt-get update`


## 2.3 – Build OpenSSL

Now we can download the specific OpenSSL source code from our jessie-backports list.

`cd ~`

`mkdir deps`

`cd deps`

`sudo apt-get source openssl/jessie-backports`


`cd openssl-1.0.2l`

`sudo ./config --prefix="/home/pi/openssl/" shared enable-ec enable-ecdh enable-ecdsa -lanl -ldl`

`sudo make`

`sudo make install`



You should now have your OpenSSL build in the below directory: 

`/home/pi/openssl `

inside you should have the following sub-directories:

`drwxr-xr-x 3 root root 4.0K Mar  3 11:17 include`
`drwxr-xr-x 5 root root 4.0K Mar  3 11:17 ssl`
`drwxr-xr-x 2 root root 4.0K Mar  3 11:17 bin`
`drwxr-xr-x 4 root root 4.0K Mar  3 11:17 lib`



