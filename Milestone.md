## Fixed reindex and implemented MTP ( 4 - 5 months )
### Reindex Issue - Done

### Implement MTP: Merkle-tree based Proof-of-Work

Paper: https://arxiv.org/pdf/1606.03588v1.pdf

MTP is the way to prevent botnet from mining while allow normal legitimate CPU to perform proof of work. On verification part, it will take less time to process comparing with finding prove. It is better than Equihash interm of speed following the below table, excerpt from https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_biryukov.pdf

![http://i.imgur.com/wIOdIF1.png](http://i.imgur.com/wIOdIF1.png)

## Update Code Base to Bitcoin Core Lasted Version 1 - 2 months

## Implementing TOR and i2p on wallet clients 1 - 2 months

## Fixed Zerocoin Performance Problem 2 - 4 months
Currently, it doesn't do parallel verification on spending zerocoin transaction. It can take less time if we can parallel verification spending txs. As a result, it can include more than one spending tx per block.

## Implementing trustless setup in Zerocoin Protocol 6 - 12 months
Based on the academic paper, it is allow to do Zerocoin protocol without trust setup phase. We will look into it, and will implement it, if it is possible.

## Crosschain or using ZCoin on other platforms such as Ethereum 3 - 6 months
Looking for details.

