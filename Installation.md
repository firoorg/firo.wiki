Binary files for Windows and Mac can be found on the Releases page here:

https://github.com/zcoinofficial/zcoin/releases

If you want to compile the program from source, the following instructions are for running on Mainnet based on Ubuntu 16.04.

GUI

    sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
    sudo apt-get install libdb4.8-dev libdb4.8++-dev
    sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
    sudo apt-get install libboost-all-dev
    sudo apt-get install libminiupnpc-dev
    sudo apt-get install qt4-default libqt4-dev libprotobuf-dev protobuf-compiler
    git clone https://github.com/zcoinofficial/zcoin.git
    cd zcoin
    qmake -spec /usr/share/qt4/mkspecs/linux-g++-64 -o Makefile zcoin.pro
    make -f Makefile
    ./zcoin-qt

With some installations of Ubuntu, there appears to be a bug with Unity that results in missing application menus as documented [here](https://bugs.launchpad.net/ubuntu/+source/bamf/+bug/1532226). This can be resolved for the current session by waiting for the wallet to load, and once it is loaded, open up a terminal window and type this:
`initctl restart unity-panel-service` which should restore your menu.
    
Daemon

    sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
    sudo apt-get install libdb4.8-dev libdb4.8++-dev
    sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
    sudo apt-get install libboost-all-dev
    sudo apt-get install libminiupnpc-dev
    git clone https://github.com/zcoinofficial/zcoin.git
    cd zcoin/src
    make -f makefile.unix
    ./zcoind --daemon
    put "rpcuser=YOURUSERNAMEEVERUWANT
	 rpcpassword=YOURPASSWORDEVERYOUWANT" in ~/.zcoin/zcoin.conf

If you're behind a firewall, please open/forward port 8168 for the daemon.

Community-provided installation instructions for Ubuntu 14.04: 

https://gist.github.com/marsmensch/70fb2642bfac22a36c115425da720ef6