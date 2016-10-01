Currently you can mine ZCoin with only CPU. It can achieve in following ways,

### GUI
Help > Debug Window -> Console
then type "setgenerate true or (# of cores)"

![GUI](http://i.imgur.com/3Z86S3N.png)

### Daemon
./zcoind –daemon
Then, run:
./zcoind setgenerate true (# of cores)

In case you want to stop miner, please type "setgenerate false" 
![Stop mining](http://i.imgur.com/Uw8mthj.png)

In order to see you hashrate, please type "gethashespersec"
![gethashspersec](http://i.imgur.com/ywoahCp.png)