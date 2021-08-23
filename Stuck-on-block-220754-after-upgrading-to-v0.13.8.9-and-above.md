_This is a **legacy article.** It may no longer be accurate or up to date._

# Do not use for v0.14

## Local wallet/Znode stuck on block 220754

If you missed the mandatory upgrade and your wallet or node(s) are stuck on block **220754**, you will need to unstuck them. Please **upgrade to v0.13.8.10 first** before continuing with this guide.

[Download latest Zcoin release](https://github.com/zcoinofficial/zcoin/releases)

**zcoin-qt**

 Help -> Debug Console and enter

    reconsiderblock 6107425d088589dcb6fe693a5ce3a928424048fb43cad6215e83e0ef4e01d63d

**zcoind**

    ./zcoin-cli reconsiderblock 6107425d088589dcb6fe693a5ce3a928424048fb43cad6215e83e0ef4e01d63d

Close zcoin-qt or zcoind and delete `zncache.dat` and `znpayments.dat` that are located in the Zcoin home directory:

    Linux
    ~/.zcoin
    
    OSX
    ~/Library/Application\ Support/zcoin/
    
    Windows
    %appdata%\zcoin

Start Zcoin again. The blocks should be syncing after some time.

## Znode stuck on a block/keeps going to EXPIRED/NEW_START_REQUIRED after updating

With almost half the number of Znodes going down due to the required hard fork for the mandatory upgrade, there are reports of Znodes getting stucks on blocks other than 220754. This problem is expected to continue until the majority of Znodes have upgraded to v0.13.8.9 and above.

The steps to resolve this issue is as follows:

1. Get the block number where it is stuck at with 

        ./zcoin-cli getinfo 

    For this example we will be using block 222379 as the stuck block.

2. Using [https://explorer.zcoin.io/](https://explorer.zcoin.io/), find the block hash of the next block. For this example, the next block is 222380 and its hash is `7f3fec80ce65fd6d512e6afea25d0ee6124ca4fe9d34d223604f0df50d7f8814`.

3. With the block hash above, the `reconsiderblock` command is used. Example:

        ./zcoin-cli reconsiderblock 7f3fec80ce65fd6d512e6afea25d0ee6124ca4fe9d34d223604f0df50d7f8814

4. Stop `zcoind` with
 
        ./zcoin-cli stop

5. Delete `zncache.dat` and `znpayments.dat` that are located in the Zcoin home directory.

        rm -v ~/.zcoin/zncache.dat
        rm -v ~/.zcoin/znpayments.dat

6. Start `zcoind` again. The blockchain should start syncing again. When it is completed, you can Start Alias your Znode from the local wallet.