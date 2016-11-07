The roadmap should be read sequentially.

## Launch own Zcoin mining pool (1 month)
To remove reliance on third party pools and give options to miners.

## Fix reindex and implement MTP ( 4 - 5 months )

### Reindex Issue - Fixed on 18 October 2016

### Implement MTP: Merkle-tree based Proof-of-Work

Paper: https://arxiv.org/pdf/1606.03588v1.pdf

We believe MTP is the way to prevent botnets from mining while allowing normal legitimate CPUs to perform proof of work. On the verification end, it will take less time to process compared with finding proof. It is better than Equihash in term of verification speed following the below table, excerpt from https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_biryukov.pdf

![http://i.imgur.com/wIOdIF1.png](http://i.imgur.com/wIOdIF1.png)

## Update Code Base to Bitcoin Core Latest Version 1 - 2 months

## Improve minting/spending process to make it more user-friendly to have auto selection to denominations to mint/spend. 1 month

## Implementing TOR and i2p on wallet clients 1 - 2 months

## Further performance improvements to Zerocoin 2 - 4 months
Currently, our implementation doesn't do parallel verification on Zerocoin spend transactions. Once implemented, Zerocoin spend transactions can be sped up and there can be more than one spending transaction per block.

## Implementing trustless setup in Zerocoin Protocol 6 - 12 months
Based on an academic paper, it may be possible to implement the Zerocoin protocol without a trusted setup phase. We will do further research into this, and will implement it if it is possible.

## Distributed Market - If no darkmarkets accept ZCoin at that time 6 - 12 months
