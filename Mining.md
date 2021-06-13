
# Pool FLO Mining: Quick Start Guide

## Create account
- Register [here](https://rm-pool.duckdns.org/index.php?page=register), or [Login](https://rm-pool.duckdns.org/index.php?page=login) if you already have account
- After registration verify your email by opening the link sent to your email Inbox (check spam if its not in Inbox).
- Create a [worker](https://rm-pool.duckdns.org/index.php?page=account&action=workers) that will be used by the miner to login

## CPU Mining

### Windows
Download the software from [here](https://sourceforge.net/projects/cpuminer/) and extract it to a folder. Create a *.bat* file in the same folder with the following content
```
./minerd.exe -o stratum+tcp://rm-pool.duckdns.org:3333 -a scrypt -u <user>.<worker> -p <workerpassword>
```
Run the bat file.
**Note:** Remember to replace `<user>`, `<worker>` and `<workerpassword>` with the login/worker details created in step 1.

### Linux
#### Install pre-requisites
```
sudo apt-get update 
sudo apt-get install libcurl4-openssl-dev git  
sudo apt-get install build-essential  
sudo apt-get install autotools-dev autoconf  
sudo apt-get install libcurl3 libcurl4-gnutls-dev  
sudo apt-get checkinstall
```
#### Install cpuminer
```
git clone https://github.com/pooler/cpuminer  
cd cpuminer  
./autogen.sh  
CFLAGS="-march=native" ./configure  
sudo make  
```
```
sudo make install  
```
(or) in some cases
```
sudo checkinstall
```
#### Start miner
Run the following command to start the miner
```
minerd -o stratum+tcp://rm-pool.duckdns.org:3333 -a scrypt -u <user>.<worker> -p <workerpassword>
```
**Note:** Remember to replace `<user>`, `<worker>` and `<workerpassword>` with the login/worker details created in step 1.

## GPU Mining

### Windows
The appropriate version for windows can be downloaded from [here](https://cryptomining-blog.com/460-download-cgminer-3-7-2-with-gpu-support-for-windows/) or [github](https://github.com/ckolivas/cgminer). 
- Extract the files to a folder.
- Delete or rename cgminer.conf
- Run the following command to start the miner
```
./cgminer --scrypt -o stratum+tcp://rm-pool.duckdns.org:3333 -u <user>.<worker> -p <workerpassword>
```
**Note:** Remember to replace `<user>`, `<worker>` and `<workerpassword>` with the login/worker details created in step 1.

**TIPS:** (Windows Only) You can create a `.bat` file with the command and run it.

## ASIC Mining
ASIC miner units are mining devices that are manufactured specifically to mine cryptocurrencies. ASIC mining for FLO can be set up as follows.
- Access the ASIC-miner admin panel by the instruction given by the manufacturer (usually, by entering the local IP address of the ASIC unit in the browser).
- Login to the admin panel
- Edit the coin configurations as follows
```
Coin: FLO
Algorithm: scrypt
```
- Enter the pool configuration as follows
```
Protocol: stratum+tcp
Pool URL/port: rm-pool.duckdns.org:3333
User: <user>.<worker>
Password: <workerpassword>
```
Note: in some cases, if protocol input is not separate, then it is entered in pool URL Input as `stratum+tcp://rm-pool.duckdns.org:3333`.
