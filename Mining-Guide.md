Currently you can mine ZCoin with only CPU. It can achieve in following ways,

### GUI
Help > Debug Window -> Console
then type "setgenerate true or (# of cores)"

### Daemon
./zcoind –daemon
Then, run:
./zcoind setgenerate true (# of cores)

In case you want to stop miner, please type "setgenerate false" 

In order to see you hashrate, please type "gethashespersec"