_This is a **legacy article.** It may no longer be accurate or up to date._

In order to use the Zerocoin feature, you have to mint from ZCoin to Zerocoin first with CLI command `mintzerocoin <1,10,25,50>` or with the `Mint Zerocoin` button in the GUI (the GUI wallet only supports minting one Zerocoin at a time right now).  

Mint Zerocoin with the CLI:  

![Mint Zerocoin with Command Line](https://i.imgur.com/iFWwNse.png)

Mint Zerocoin with the GUI:  

![Mint Zerocoin with GUI](https://i.imgur.com/QM81chc.png)

Wait for at least 7 confirmations, then you will be able to spend Zerocoin back to ZCoin.

![Wait for 7 confirming](http://i.imgur.com/rneJsKV.png)

After 7 confirmations, you can click `spend zerocoin` or type `spendzerocoin <amount>` in the debug window.

Spend Zerocoin with the CLI:  

![Spend Zerocoin with Command](http://i.imgur.com/HaPdtfb.png)

Spend Zerocoin with the GUI:  
 
![Spend Zerocoin with GUI](http://i.imgur.com/P0ftbEb.png)

After you get ZCoin back from spending Zerocoin, you can send that fully untraceable coin to another address. In order to use the coin, you have to enable Coin Control Features in the wallet software following pictures.  

Menu -> Settings -> Options -> Display  

![Enabled Coin Control](http://i.imgur.com/fpJHHSU.png)

After you have enabled Coin Control, the UI in wallet will change to look like this:

![After enabled coin control](http://i.imgur.com/c08Wr4v.png)

Click the `Inputs` button:  

![Select Input](http://i.imgur.com/VIc1DR0.png)

Select ZCoin that comes from the Zerocoin spend transaction:  

![Select ZCoin from spend zerocoin transaction](http://i.imgur.com/nEw9zWy.png)

In this example, the coin address aDUGA5D33JMbtTkSaqzYPNr59KL7bqwgAk has ZCoin from a Zerocoin spend transaction.  

![Cross reference](http://i.imgur.com/yqMf6jk.png)

We then send the untraceable ZCoin from aDUGA5D33JMbtTkSaqzYPNr59KL7bqwgAk to aB8BhaB3syNJB6SCiKtmZ7SRtBLKnHdfjQ:  
 
![Sending ZCoin](http://i.imgur.com/tSxfr4G.png)

After we click `Send`, the transaction will show up on the Transactions page:
![Send ZCoin to destination](http://i.imgur.com/9Rus6AL.png)

Now to prove that we just sent ZCoin to a destination address with a coin that is untraceable. 

Go to a Zcoin block explorer to verify the example ZCoin transaction 08886c279e44f34b6af9cde36fa376aeb7ec3bbd538db71abe0327a709d2d77b:  

![Getting TX id for checking in ABE explorer](http://i.imgur.com/pr2icbr.png)

You can find an example ZCoin block explorer here: http://zcoin.rocks/chain/ZCoin

Enter the txid in the ZCoin block explorer:  

![Insert tx id in the ABE explorer](http://i.imgur.com/uJQy9AU.png)

You will see the inputs tx in the result page:  

![Checking Input TX](http://i.imgur.com/XfyufSf.png)

Click the "Previous Output" section:  

![Spend Zerocoin Tx](http://i.imgur.com/3RPO96k.png)

As you can see, it shows that the "from address" is "Unknown", including a ScriptSig that indicates meaningless contents - this is the Zerocoin spend proof.  