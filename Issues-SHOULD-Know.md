# Re-indexing the wallet
The way that the zerocoin feature is currently designed, the wallet must re-index the blockchain each time it is opened. This issue is a top priority that we intend to fix as soon as possible. 

In the mean time, we recommend that you keep the wallet open so that it does not have to re-index. One way to do this conveniently is to host the wallet on a cloud service like Azure or EC2 so that you don't have to close the wallet when you want to turn off your computer. 

Another way is put the wallet in a VM and then pause the wallet instead when you want to shutdown your computer. As a result, when you open it again, it doesn't need to sync from beginning.

![Re-indexing issue](http://i.imgur.com/4OB33mB.png)