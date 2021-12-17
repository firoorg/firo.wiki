Firo QT wallet version 0.14.9.2 introduces MTP stripping. This greatly reduces the blockchain size on disk.

You can still use the existing, non-stripped blockchain with version 0.14.9.2 of the wallet. Upgrading to the smaller blockchain will require syncing from scratch, so do not it if you urgently need to use your wallet.

**WARNING: Backup your wallet.dat before starting.** Do NOT delete the blockchain folder. If you perform this operation on a masternode, be aware what can happen.

1. Ensure that your Firo-QT wallet is not running.
2. In your [Firo data directory,](https://github.com/firoorg/firo/wiki/Default-data-directories) delete the following folders:
```
blocks
chainstate
evodb
llmq
```
3. Start your Firo-QT wallet again. It will sync from scratch.