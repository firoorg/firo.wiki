Currently you can only mine ZCoin with a CPU. Instructions for mining:

### GUI  
Menu -> Help -> Debug Window -> Console  
Then type `setgenerate true or (# of cores)`

![GUI](http://i.imgur.com/3Z86S3N.png)  

### Daemon  
`./zcoind –daemon`  
Then, run:  
`./zcoind setgenerate true (# of cores)`  

In case you want to stop the miner, type `setgenerate false`  
![Stop mining](http://i.imgur.com/Uw8mthj.png)  

In order to see your hashrate, type `gethashespersec`  
![gethashspersec](http://i.imgur.com/ywoahCp.png)  