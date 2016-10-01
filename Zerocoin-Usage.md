In order to use Zerocoin feature, you have to mint from ZCoin to zercoin first with command line mintzerocoin <1,10,25,50> or with GUI that support only one ZCoin at moment, you can click Mint Zerocoin following the below pictures. 

Mint Zerocoin with Command Line
![Mint Zerocoin with Command Line](https://i.imgur.com/iFWwNse.png)

Mint Zerocoin with GUI
![Mint Zerocoin with GUI](https://i.imgur.com/QM81chc.png)

Wait for at least 7 confirmations, you will be able to spend zerocoin back to ZCoin following pictures.

![Wait for 7 confirming](http://i.imgur.com/rneJsKV.png)

After 7 confirmations, you can click spend zerocoin or type "spendzerocoin 1" following below pictures.

Spend Zerocoin with Command
![Spend Zerocoin with Command](http://i.imgur.com/HaPdtfb.png)

Spend Zerocoin with GUI
![Spend Zerocoin with GUI](http://i.imgur.com/P0ftbEb.png)

Now after you get ZCoin back from spending zerocoin, you can use that fully untraceable coin to other people or destinations. In order to use the coin, you have to enable Coin Control Features in the wallet software following pictures. 

Settings -> Options -> Display
![Enabled Coin Control](http://i.imgur.com/fpJHHSU.png)

After you have enabled Coin Control, The UI in wallet will change to following picture.
![After enabled coin control](http://i.imgur.com/c08Wr4v.png)

Click Inputs... butoon
![Select Input](http://i.imgur.com/VIc1DR0.png)

After that select ZCoin that comes from the spend zerocoin transaction.
![Select ZCoin from spend zerocoin transaction](http://i.imgur.com/nEw9zWy.png)

For cross reference, below picture is in transaction list, the coin address aDUGA5D33JMbtTkSaqzYPNr59KL7bqwgAk is ZCoin from spend zerocoin transaction. 

![Cross reference](http://i.imgur.com/yqMf6jk.png)

I send to aB8BhaB3syNJB6SCiKtmZ7SRtBLKnHdfjQ for testing purpose, following the below picture.
![Sending ZCoin](http://i.imgur.com/tSxfr4G.png)

After clicked "Send", in Transactions page will show the transaction as below picture.
![Send ZCoin to destination](http://i.imgur.com/9Rus6AL.png)

Here you just send ZCoin to destination with a coin with untraceable. 

So, we go though the ABE explorer to verify transaction 08886c279e44f34b6af9cde36fa376aeb7ec3bbd538db71abe0327a709d2d77b
from below picture.
![Getting TX id for checking in ABE explorer](http://i.imgur.com/pr2icbr.png)

Putting the txid in the ABE explorer, and Search 
![Insert tx id in the ABE explorer](http://i.imgur.com/uJQy9AU.png)

You will see Inputs tx in the result page, following picture.
![Checking Input TX](http://i.imgur.com/XfyufSf.png)

Click at "Previous Output" section. It will show following picture.
![Spend Zerocoin Tx](http://i.imgur.com/3RPO96k.png)

As you can see, it shows in "From address" is Unknown, including ScriptSig that indicates meaningless contents - spend zerocoin proof actually. 