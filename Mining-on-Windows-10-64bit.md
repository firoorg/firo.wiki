Windows 10 64bit version guide to running Zcoin natively on Bash 
:(There are issues with IPv6 sockets with WSL, so you must disable it. Use this zcash.conf file)
Install Windows 10 anniversary edition.
Enable Bash for Windows:http://www.omgubuntu.co.uk/2016/08/enable-bash-windows-10-anniversary-update
Now Do this in the in the Bash window

`sudo apt-get install software-properties-common`

`sudo add-apt-repository ppa:bitcoin/bitcoin`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`

`sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils`

`sudo apt-get install libboost-all-dev`

`sudo apt-get install libminiupnpc-dev`

`git clone https://github.com/zcoinofficial/zcoin.git`

`cd zcoin/src`

`make -f makefile.unix`

`./zcoind --daemon`

Now to make the Config file do this:

`mkdir -p ~/.zcoin`

`nano ~/.zcoin/zcoin.conf`

Enter the following in the file:

`rpcuser=user`

`rpcpassword=password`

`onlynet=ipv4`

`daemon=1`

`txindex=1`

`rpcallowip=127.0.0.1`

`rpcbind=127.0.0.1`

`rpcport=18232`

`bind=0.0.0.0`

`port=18233`

Then save the file (within nano you do this via CTRL+X then Y).
Commands to mine and stop and others
Then Run ./zcoind setgenerate true to mine

`./zcoind getinfo  `

`./zcoind getmininginfo`

`./zcoind stop`

Credit: jeewaka from zcoin.slack.com