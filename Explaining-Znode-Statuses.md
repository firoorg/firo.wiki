_This guide is for **Legacy Znodes**. It is not to be used with the new v0.14 Deterministic Znodes._

If you look at the Znode list in your wallet, you will likely spot four different statuses:

* `PRE_ENABLED`
* `ENABLED`
* `EXPIRED` and
* `NEW_START_REQUIRED`

Here's what they mean.

### `PRE_ENABLED`
Your node just came online and is waiting to get `ENABLED`. After 10-20 minutes the status should change to `ENABLED`. If it takes a little longer, please just wait it out. Nodes don't get stuck in this state. They will either change to `ENABLED` or `EXPIRED`. If the status changes to `EXPIRED`, your node is likely misconfigured. Please go back to the [setup guide](https://zcoin.io/zcoin-znode-setup-guide/) and double-check your settings.

### `ENABLED`
All good! You’re a member of the Znode family and all queued up for your next payment. Please read [this article](https://zcoin.io/understanding-znode-payments/) to understand how the Znode queue works.

### `EXPIRED`
Uh-oh! Your node hasn’t been online for more than 65 minutes. If you fix this now, you can get back in line. 

### `NEW_START_REQUIRED`
This means you have to restart your Znode from your wallet. Znodes report this status when they have been offline for more than 180 minutes. Before you click the start button, please make sure both your wallet and Znode show this status. Log on to your Znode and follow the instructions on Znode Diagnosis [here](https://github.com/zcoinofficial/zcoin/wiki/Znode-Diagnostics).