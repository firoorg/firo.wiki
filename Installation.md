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
    sudo apt install libminiupnpc-dev
    sudo apt-get install libzmq3-dev
    sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler
    sudo apt-get install libqrencode-dev
    git clone https://github.com/zcoinofficial/zcoin.git
    cd zcoin
    git checkout core_upgrade
    ./autogen.sh
    ./configure
    make
    cd src/qt
    ./zcoin-qt

Daemon

    sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt-get update
    sudo apt-get install libdb4.8-dev libdb4.8++-dev
    sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
    sudo apt-get install libboost-all-dev
    sudo apt install libminiupnpc-dev
    sudo apt-get install libzmq3-dev
    sudo apt-get install libqrencode-dev
    git clone https://github.com/zcoinofficial/zcoin.git
    cd zcoin
    git checkout core_upgrade
    ./autogen.sh
    ./configure
    make
    cd src
    ./zcoind

Make sure to set your rpcuser and password in ~/.zcoin/zcoin.conf

    rpcuser=YOURUSERNAMEEVERUWANT
    rpcpassword=YOURPASSWORDEVERYOUWANT



With some installations of Ubuntu, there appears to be a bug with Unity that results in missing application menus as documented [here](https://bugs.launchpad.net/ubuntu/+source/bamf/+bug/1532226). This can be resolved for the current session by waiting for the wallet to load, and once it is loaded, open up a terminal window and type this:
`initctl restart unity-panel-service` which should restore your menu.
    
Daemon

    sudo apt install software-properties-common
    sudo add-apt-repository ppa:bitcoin/bitcoin
    sudo apt update
    sudo apt install libdb4.8-dev libdb4.8++-dev
    sudo apt install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
    sudo apt install libboost-all-dev
    sudo apt install libminiupnpc-dev
    git clone https://github.com/zcoinofficial/zcoin.git
    cd zcoin/src
    make -f makefile.unix
    ./zcoind --daemon
    put "rpcuser=YOURUSERNAMEEVERUWANT
	 rpcpassword=YOURPASSWORDEVERYOUWANT" in ~/.zcoin/zcoin.conf

If you're behind a firewall, please open/forward port 8168 for the daemon.

Community-provided installation instructions for Ubuntu 14.04: 

https://gist.github.com/marsmensch/70fb2642bfac22a36c115425da720ef6