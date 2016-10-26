Currently you can only mine ZCoin with a CPU. Instructions for mining:

### GUI  
Menu -> Help -> Debug Window -> Console  
Then type `setgenerate true (# of cores)`

![GUI](http://i.imgur.com/3Z86S3N.png)  

To stop the miner, type `setgenerate false`  

![Stop mining](http://i.imgur.com/Uw8mthj.png)  

To see your hashrate, type `gethashespersec`  

![gethashspersec](http://i.imgur.com/ywoahCp.png)  

### Daemon  
`./zcoind –daemon`  
Then, run:  
`./zcoind setgenerate true (# of cores)`  

To stop the miner, run `./zcoind setgenerate false`   

To see your hashrate, run `./zcoind gethashespersec`  