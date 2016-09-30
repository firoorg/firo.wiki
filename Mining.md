In order to mine with ZCoin, currently you have 2 options 

GUI
Help > Debug Window -> Console
then type "setgenerate true or (# of cores)"

Daemon
./zcoind –daemon
Then, run:
./zcoind setgenerate true (# of cores)

In case you want to stop miner, please type "setgenerate false" 

In order to see you hashrate, please type "gethashespersec"