Integration guide for **FIRO on the native Firo network**. Transparent, EX and Spark addresses use the same coin and blockchain. For rsFIRO tokens on Ethereum and BNB Smart Chain, see the [separate rsFIRO section below](#rsfiro-on-ethereum-and-bnb-smart-chain).

Firo supports transparent transactions and optional private transactions through Lelantus Spark. **Firo's transparent addresses work like Bitcoin addresses**, with publicly visible balances and transaction histories. Transparent transfers record their inputs, outputs and amounts on the blockchain. An exchange can accept deposits, hold funds and process withdrawals entirely through Firo's transparent transaction system, without offering Spark deposits or withdrawals.

Exchanges requiring deposits funded by transparent inputs can issue [Exchange Addresses (EX addresses)](https://github.com/firoorg/firo/wiki/Exchange-Addresses), which serve a similar purpose to [Zcash's TEX addresses](https://zips.z.cash/zip-0320). Firo's network validation rules prevent direct Spark payments to EX addresses. The deposit amount, destination and funding outputs are publicly inspectable. EX addresses can be derived from existing transparent P2PKH addresses, simplifying migration by allowing exchanges to retain their existing private keys and customer associations.

The examples use Firo Core wallet RPCs. Spark support is optional; an exchange can also accept transparent/EX deposits and support Spark withdrawals without implementing Spark deposits.

Checked **23 September 2026** against **Firo Core v0.14.18.0**. Use the [latest stable release](https://github.com/firoorg/firo/releases/latest) and verify its checksums/signature. v0.14.18.0 is required for the Spark upgrade at mainnet block **1,371,000**; existing Spark funds need no migration.

## Network parameters

| Parameter | Value |
| --- | --- |
| Name / ticker | Firo / FIRO |
| Precision | 8 decimals; 1 FIRO = 100,000,000 base units |
| Target block interval | 2.5 minutes |
| Consensus | FiroPoW (a ProgPoW variant), with masternode quorum ChainLocks |
| Privacy | Lelantus Spark (Spark), no trusted setup; Dandelion propagation and Tor support |

### Default ports

| Network | Node option | P2P | JSON-RPC |
| --- | --- | ---: | ---: |
| Mainnet | Default | 8168 | 8888 |
| Testnet | `-testnet` | 18168 | 18888 |
| Regtest | `-regtest` | 18444 | 28888 |
| Devnet | `-devnet` | 38168 | 38888 |

Use the same network option with `firod` and `firo-cli`. DNS seeds are built in; see [network parameters](https://github.com/firoorg/firo/blob/v0.14.18.0/src/chainparams.cpp) and [RPC ports](https://github.com/firoorg/firo/blob/v0.14.18.0/src/chainparamsbase.cpp). For EX transfer tests on regtest, generate past its activation height of **1,000**.

## Node setup

Run a synchronized node with wallet support. Suggested `firo.conf`:

```ini
server=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
txindex=1
prune=0
```

Keep RPC private. Authenticate locally with the RPC cookie, or configure [rpcauth](https://github.com/firoorg/firo/tree/v0.14.18.0/share/rpcuser). Retaining blocks and the transaction index supports historical lookups and wallet rescans.

Applications call the same methods by HTTP POST to `http://127.0.0.1:8888/` (mainnet), using HTTP Basic authentication with the cookie's username/password or configured RPC credentials. Example request body:

```json
{"jsonrpc":"1.0","id":"exchange","method":"getblockchaininfo","params":[]}
```

Check the response's `error` before consuming `result`; `id` correlates the response with the request.

```sh
firod -daemon
firo-cli getnetworkinfo
firo-cli getblockchaininfo
firo-cli getwalletinfo
```

Check version, peers, block/header progress and tip freshness before enabling service. Back up the wallet with `backupwallet` and preserve customer/address mappings separately; test recovery. For encrypted wallets, use `walletpassphrase` with a bounded timeout and `walletlock` to relock. See [data directories](https://github.com/firoorg/firo/wiki/Default-data-directories).

## Address types and prefixes

| Type | Generate with | Receiving behavior |
| --- | --- | --- |
| Ordinary transparent P2PKH | `getnewaddress` | Public address and amount; accepts transparent transfers and Spark unshielding. |
| Exchange (EX) | `getnewexchangeaddress` | Transparent address with restrictions on incoming transactions; intended for exchanges. |
| Spark | `getnewsparkaddress` | Private receiving address; receipts require the receiving Spark wallet, not an explorer lookup. |

| Network | Transparent P2PKH | Transparent P2SH | Spark | EX |
| --- | --- | --- | --- | --- |
| Mainnet | `Z` or `a` | `3` or `4` | `sm1` | `EXX` |
| Testnet | `T` | `2` | `st1` | `EXT` |
| Regtest | `T` | `2` | `sr1` | `EXR` |
| Devnet | `T` | `2` | `sd1` | `EXD` |

Prefixes alone are insufficient validation. Transparent and EX addresses use case-sensitive Base58Check; Spark uses Bech32m. Mainnet transparent addresses are **34 characters**, EX addresses **36**, and Spark addresses **144**. P2SH is the transparent script-address format used for arrangements such as multisig; `getnewaddress` generates P2PKH.

### Mainnet examples

**Format examples only—do not send funds.** Generate your own deposit addresses.

Transparent:

```text
aGvQU2rzQpZpWGyYoFR9Fc7aVsECU9UPvK
```

EX (same key as the transparent example):

```text
EXXWfijX9yuZDpkF6hUDvBjxFzrL98nFYsCa
```

Spark:

```text
sm1vll3awl50w3e8dazhxz356zdw3jf5fyqy5tzwmjldxre3m0eg2fpyakz4hwpjwyd34ceuy9x4lqwedhyxgm7c2cn5g5ywcpgm8gjjzs2r7dere5k0cqvtwtssy60rxdt2dyed7s06n49l
```

Assign distinct customer deposit addresses and store their mappings. `getnewsparkaddress` returns a **one-element array**; extract element `0`. The other generators return strings. No payment ID or memo is needed with distinct customer addresses.

### EX receiving rules

EX addresses accept ordinary transparent transfers, including transfers from other EX addresses. They cannot receive Spark spends or mining/masternode rewards directly. For Spark funds, use two transactions:

**Spark → customer's ordinary transparent address → exchange's EX address**

Allow fees for both steps. Block rewards must first mature, then be sent through an ordinary transaction. EX outputs cannot be combined with Spark outputs in one transaction.

`getnewexchangeaddress "<EXISTING_P2PKH_ADDRESS>"` derives an EX address using the same key. It does not import that key or disable the original address; deposits to the original address retain its original rules. See [Exchange Addresses](https://github.com/firoorg/firo/wiki/Exchange-Addresses).

Custom integrations must support the EX output script (`OP_EXCHANGEADDR`, byte `0xe0`, followed by the P2PKH script), not just a different address prefix. Mainnet EX uses the three-byte Base58Check version `01 b9 bb`. Use the node's returned `scriptPubKey` and support EX outputs when spending them.

### Address validation

```sh
firo-cli validateaddress "<RECIPIENT_ADDRESS>"
```

On the intended network, accept a supported destination only when **`isvalid == true` or `isvalidSpark == true`**. Spark returns `isvalidSpark` instead of `isvalid`. `ismine` indicates local wallet ownership, not withdrawal validity. Preserve full addresses; Bitcoin-specific parsers and length limits may reject Firo addresses.

## Deposits and accounting

**Transparent/EX:** poll `listsinceblock`, persist `lastblock` after processing, and deduplicate incoming outputs by **`(txid, vout)`**. Recheck pending deposits with `gettransaction`. Apply confirmations yourself: `listsinceblock`'s `target_confirmations` changes the returned block marker, not which transactions qualify for credit. Handle conflicts and reorganizations; exclude internal transfers.

**Spark:** scan with the receiving wallet. `listsparkmints` includes received coins, even after spending, identified by `lTagHash` and `txid`. `getsparkcoinaddr "<TXID>"` returns wallet-recognized addresses, memos and amounts; its array order is not an output identifier. Account for multiple outputs and exclude change/internal transfers. Check chain inclusion before crediting. `listsparkmints` requires an unlocked wallet; balances or unspent-only lists are insufficient deposit ledgers.

Private spends do not expose a conventional sender address. For refunds, obtain and validate a customer-provided address rather than inferring one from transaction inputs.

### RPC amount units

| Results | Unit |
| --- | --- |
| Payment amounts, `getbalance`, transaction amounts, `listsparkmints[].amount`, `getsparkcoinaddr[].amount` | FIRO |
| `getsparkbalance`, `getsparkaddressbalance` | Integer base units; divide by **100,000,000** for FIRO |

In v0.14.18.0, `getsparkaddressbalance` uses the literal keys `"availableBalance: "`, `"unconfirmedBalance: "`, `"fullBalance: "` (colon and trailing space included). `getsparkbalance` uses the same names without those suffixes. Use exact decimal or integer arithmetic.

## Confirmations and ChainLocks

**ChainLocks provide block finality:** a masternode quorum signs a block, and enforcing nodes reject conflicting chains even with more proof of work. A lock also protects that block's ancestors. See the [ChainLocks explanation](https://firo.org/2021/01/28/chainlocks-activated-mainnet.html).

Check `confirmations` and `chainlock` through your synchronized node:

```sh
firo-cli gettransaction "<DEPOSIT_TXID>"
firo-cli getblockheader "<DEPOSIT_BLOCK_HASH>"
```

| Exchange policy | Crediting condition |
| --- | --- |
| Faster crediting | **At least 1 confirmation and `chainlock: true`** |
| Additional margin | More confirmations, chosen by the exchange, plus `chainlock: true` |
| ChainLock unavailable | Hold crediting or apply a separately assessed, more conservative confirmation threshold |

Choose according to deposit size, exposure and risk appetite. ChainLocks address reorganization risk under their quorum/software assumptions; extra confirmations can provide operational margin. Do not silently use the one-confirmation policy when `chainlock` is false, missing or unavailable.

`instantlock` is an **InstantSend transaction lock**, not evidence of block inclusion. Keep any zero-confirmation policy separate, and test missing locks, node restarts and loss of connectivity.

## Withdrawals

Spending requires an unlocked wallet. `getbalance` reports transparent funds; `getsparkbalance` reports Spark funds. Fund the pool used by the selected RPC, let Core calculate transaction fees, and validate the destination first. These examples use FIRO amounts and placeholder addresses.

From transparent funds to a transparent or EX address:

```sh
firo-cli sendtoaddress "<TRANSPARENT_OR_EX_ADDRESS>" 1.0
```

From transparent funds to Spark:

```sh
firo-cli mintspark '{"<SPARK_ADDRESS>":{"amount":"1.0","memo":""}}'
```

From Spark funds to Spark or an ordinary transparent address (unshielding):

```sh
firo-cli spendspark '{"<SPARK_OR_ORDINARY_TRANSPARENT_ADDRESS>":{"amount":"1.0","subtractFee":false}}'
```

In these examples, `sendtoaddress` and `spendspark` return a transaction ID; `mintspark` returns an **array of IDs**. The JSON batch form of `sendtoaddress` can also return an array. Record every ID and track broadcast/confirmation. `subtractFee` is case-sensitive and required by `spendspark`; `false` pays fees separately, so reserve enough for them. Never send directly from Spark to EX. Transparent-to-Spark mint amounts and Spark-to-transparent unshielded amounts are public.

Reconcile an RPC timeout before retrying: payment RPCs are not idempotent. See the [Spark RPC reference](https://github.com/firoorg/firo/wiki/Spark-RPC-Commands) and [release implementation](https://github.com/firoorg/firo/blob/v0.14.18.0/src/wallet/rpcwallet.cpp).

Before launch, test deposit → credit → sweep → withdrawal for every supported address type, including restart recovery and ambiguous RPC outcomes. Arrange test funds and review your confirmation policy with the integration contacts below.

## Economics

The [2024 tokenomics change](https://firo.org/2024/09/01/finalized-tokenomics-2024.html) replaced periodic halvings. The subsidy is **6.25 FIRO/block**, followed by perpetual **1 FIRO/block** tail emission after the initial issuance target of approximately **21.4 million FIRO**. There is no permanent 21.4-million maximum supply.

| Recipient | Share | FIRO/block, excluding fees |
| --- | ---: | ---: |
| Masternodes | 70% | 4.375 |
| Miners | 5% | 0.3125 |
| Development | 15% | 0.9375 |
| Community | 10% | 0.625 |

## rsFIRO on Ethereum and BNB Smart Chain

**rsFIRO (Rosen-wrapped FIRO)** is a bridged representation of native FIRO on Ethereum and BNB Smart Chain (BSC). When FIRO is bridged through [Rosen Bridge](https://app.rosen.tech/), native FIRO is held in the bridge's reserves and rsFIRO is received on the destination network after applicable fees. Holders can redeem rsFIRO through the bridge for native FIRO.

rsFIRO is a standard ERC-20 token on both networks. Its transfers, amounts and balances are public, and it does not include Spark privacy functionality. Exchanges can support rsFIRO using their EVM token infrastructure for each network. Backing and redemption depend on Rosen Bridge and its Guard federation.

Mainnet token details, checked **29 September 2026** against [Rosen's official FIRO token map](https://github.com/rosen-bridge/contract/blob/dev/tokensMap/FIRO.mainnet-public-launch.json) and the [Firo launch announcement](https://firo.org/2026/09/15/rsfiro-live.html):

| Network | Token contract and explorer | Decimals | Gas currency |
| --- | --- | ---: | --- |
| Ethereum mainnet | [0x2744ea5ac9b11cb5e3cd63d3a88e858336aeddc2](https://etherscan.io/token/0x2744ea5ac9b11cb5e3cd63d3a88e858336aeddc2) | 8 | ETH |
| BNB Smart Chain mainnet | [0x13cDb5F7f398F6AF2CC3B34EB04476af3488853f](https://bscscan.com/token/0x13cDb5F7f398F6AF2CC3B34EB04476af3488853f) | 8 | BNB |

**Native FIRO and rsFIRO require separate network support.** The Firo Core RPCs and EX addresses in this guide apply to native FIRO. Supporting native FIRO does not automatically enable rsFIRO deposits. Match rsFIRO deposits to the correct network and token contract; the contract addresses above are not customer deposit addresses.

Use the [official bridge](https://app.rosen.tech/) and [bridging instructions](https://firo.org/2026/09/15/rsfiro-live.html#bridging-firo-to-ethereumbnb-chain), and check the current route, fees and receiving amount before transferring.

## Support

- Explorers: [Firo Explorer](https://explorer.firo.org), [Blockbook](https://blockbook.firo.org). Spark addresses/private payment amounts are not publicly searchable.
- [Current exchanges and swap services](https://firo.org/get-firo/buy-firo/).
- Integration, test funds and upgrade coordination: **reuben@firo.org** / **anwar@firo.org**.
