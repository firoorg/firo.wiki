This guide covers integrating **FIRO on the native Firo network** with Firo Core. Spark and EX addresses use the same coin and blockchain; they are not separate assets or networks.

Last checked: **23 September 2026**, against **Firo Core v0.14.18.0**. Always deploy the [latest stable release](https://github.com/firoorg/firo/releases/latest), verify the published checksums/signature, and read its upgrade instructions. v0.14.18.0 is mandatory for the Spark upgrade activated at mainnet block **1,371,000**. Existing Spark funds do not require migration or reminting. See the [release notes](https://github.com/firoorg/firo/releases/tag/v0.14.18.0).

## Integration overview

1. Run a fully synchronized Firo Core node with wallet support and a backed-up wallet.
2. Choose your deposit address type: ordinary transparent, EX, or Spark. Use EX if your exchange requires deposits to arrive through a transparent transaction. Spark deposits require wallet-based scanning and accounting.
3. Generate a separate deposit address for each customer and persist the customer/address mapping in your own system.
4. Validate withdrawal addresses with the node, including their network. Support Spark withdrawals even if your deposit service uses transparent or EX addresses.
5. Choose a [ChainLock-aware confirmation policy](#confirmations-and-chainlocks) that matches your risk appetite. Reconcile wallet transactions with your ledger and handle conflicts and reorganizations.

## Network parameters

| Parameter | Value |
| --- | --- |
| Name / ticker | Firo / FIRO |
| Decimal places | 8; 1 FIRO = 100,000,000 base units |
| Target block interval | 2.5 minutes |
| Proof of work | FiroPoW, a ProgPoW variant |
| Additional finality | Masternode quorum ChainLocks |
| Current privacy protocol | Lelantus Spark, usually called Spark; no trusted setup |
| Network privacy | Dandelion transaction propagation; Tor support |

### Default ports

| Network | Node option | P2P | JSON-RPC | Spark prefix | EX prefix |
| --- | --- | ---: | ---: | --- | --- |
| Mainnet | Default | 8168 | 8888 | `sm1` | `EXX` |
| Testnet | `-testnet` | 18168 | 18888 | `st1` | `EXT` |
| Regtest | `-regtest` | **18444** | 28888 | `sr1` | `EXR` |
| Devnet | `-devnet` | 38168 | 38888 | `sd1` | `EXD` |

Use the same network option with both `firod` and `firo-cli`. Testnet, regtest and devnet coins have no mainnet value. Regtest has its own activation heights: in v0.14.18.0, EX outputs activate at block 1,000, so generate past that height before testing EX transfers.

### Node setup

Download `firod` and `firo-cli` from the release above. A minimal exchange node configuration in `firo.conf` is:

```ini
server=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
txindex=1
prune=0
```

Keep RPC private. Local clients can use the node's RPC authentication cookie; for a service with separate credentials, configure `rpcauth` using the [RPC authentication helper](https://github.com/firoorg/firo/tree/v0.14.18.0/share/rpcuser). Do not expose the RPC port to the public Internet. The full transaction index supports historical transaction lookups; retaining blocks allows rescans and recovery. See [default data directories](https://github.com/firoorg/firo/wiki/Default-data-directories).

```sh
firod -daemon
firo-cli getnetworkinfo
firo-cli getblockchaininfo
firo-cli getwalletinfo
```

Check the running version, peers, chain, `blocks`, `headers`, `verificationprogress` and the freshness of the chain tip before enabling deposits or withdrawals. Matching block/header counts alone do not establish synchronization if the node has lost its peers. Keep monitoring synchronization and connectivity after launch. Back up the wallet before upgrades and test restoring it; keep the customer/address mapping backed up separately.

The node already includes DNS seeds; a normal installation does not need manual `addnode` entries. Mainnet seeds in v0.14.18.0 are `amsterdam.firo.org`, `australia.firo.org`, `chicago.firo.org`, `london.firo.org`, `frankfurt.firo.org`, `newjersey.firo.org`, `sanfrancisco.firo.org`, `tokyo.firo.org` and `singapore.firo.org`. Network definitions live in [chainparams.cpp](https://github.com/firoorg/firo/blob/v0.14.18.0/src/chainparams.cpp) and [chainparamsbase.cpp](https://github.com/firoorg/firo/blob/v0.14.18.0/src/chainparamsbase.cpp).

## Address types

| Type | Mainnet format | Generate with | Integration behavior |
| --- | --- | --- | --- |
| Ordinary transparent | Base58Check; commonly `a…` for P2PKH | `getnewaddress` | Public receiving address and amounts; can receive ordinary transfers and Spark unshielding transactions. |
| Exchange (EX) | Base58Check, **`EXX…`, 36 characters** | `getnewexchangeaddress` | Transparent address with a special output script that disallows direct private spends and direct block rewards. |
| Spark | Bech32m, **`sm1…`, 144 characters** | `getnewsparkaddress` | Private receiving address. Detect and identify receipts through your Spark wallet; the address cannot be looked up on a public explorer. |

Prefixes are visual hints, not validation rules. Preserve the complete address, provide enough space in forms/databases for Spark addresses, and validate the checksum and network with Firo Core. Generic Bitcoin address libraries may reject Firo's prefixes, EX scripts or long Spark addresses.

### Complete mainnet examples

These addresses were generated in an isolated, unfunded example wallet. **For format/validation testing only; do not send funds to them. Generate your own deposit addresses.**

Ordinary transparent:

```text
aGvQU2rzQpZpWGyYoFR9Fc7aVsECU9UPvK
```

EX exchange address (derived from the transparent example above):

```text
EXXWfijX9yuZDpkF6hUDvBjxFzrL98nFYsCa
```

Spark:

```text
sm1vll3awl50w3e8dazhxz356zdw3jf5fyqy5tzwmjldxre3m0eg2fpyakz4hwpjwyd34ceuy9x4lqwedhyxgm7c2cn5g5ywcpgm8gjjzs2r7dere5k0cqvtwtssy60rxdt2dyed7s06n49l
```

### Generating deposit addresses

```sh
# Ordinary transparent deposit address; the optional label is local metadata.
firo-cli getnewaddress "customer-123"

# New EX deposit address; this RPC does not take a customer label.
firo-cli getnewexchangeaddress

# New Spark deposit address.
firo-cli getnewsparkaddress
```

In v0.14.18.0, `getnewaddress` and `getnewexchangeaddress` return a string. **`getnewsparkaddress` returns a one-element JSON array**, so extract element `0`. `getsparkdefaultaddress` also returns an array and always refers to the wallet's default Spark address; use `getnewsparkaddress` when assigning distinct customer addresses. No payment ID or memo is required when each customer has a distinct address.

An existing P2PKH transparent address can be converted to its EX form:

```sh
firo-cli getnewexchangeaddress "<EXISTING_P2PKH_ADDRESS>"
```

Both forms use the same private key, but have different receiving scripts. Conversion does not import a private key, prove ownership, disable the old address, or apply EX restrictions to funds sent to the old transparent address. Verify that you control the key and retain both address mappings when migrating an existing deposit service. This conversion does not support P2SH addresses.

### EX deposit rules

EX addresses are intended for exchanges with additional deposit requirements. Customers should use the EX address supplied by the exchange.

| Payment route | Allowed? |
| --- | --- |
| Ordinary transparent or EX funds → EX address | Yes |
| Spark spend → EX address, directly | No |
| Legacy Lelantus spend → EX address, directly | No |
| Mining or masternode reward paid directly to EX | No |
| Spark → customer's ordinary transparent address → EX | Yes, as two separate transactions |
| Mature mining/masternode reward → EX in a later ordinary transaction | Yes |

For customers holding Spark funds, instruct them to **unshield to an ordinary transparent address they control, then send a separate transparent transaction to the exchange's EX address**. Allow for fees on both transactions. Wallets may assist with this flow, but a direct Spark-to-EX spend is not valid. EX rules govern how the deposit arrives; they do not establish the full history or ownership of the funds. See [Exchange Addresses](https://github.com/firoorg/firo/wiki/Exchange-Addresses).

For custom address encoders and transaction builders:

- Mainnet P2PKH version: `82` (`0x52`); P2SH version: `7` (`0x07`).
- Mainnet EX version: the **three bytes** `01 b9 bb`, followed by the 20-byte public-key hash and normal Base58Check checksum. Do not assume a one-byte version.
- EX output script: `OP_EXCHANGEADDR OP_DUP OP_HASH160 <20-byte pubkey hash> OP_EQUALVERIFY OP_CHECKSIG`; `OP_EXCHANGEADDR` is `0xe0`. The decoded script type is `exchangeaddress`.
- Spark uses Firo's Spark address encoding, not a Bitcoin SegWit address format. Use Firo Core or the [Spark implementation](https://github.com/firoorg/firo/blob/v0.14.18.0/src/libspark/keys.cpp).

Prefer the `scriptPubKey` returned by `validateaddress` for transparent/EX destinations. Re-encoding an EX destination as ordinary P2PKH removes its receiving restrictions. Indexers, custody software and signing systems must support the EX script when receiving **and spending** EX outputs.

### Validating a withdrawal address

```sh
firo-cli validateaddress "<RECIPIENT_ADDRESS>"
```

The v0.14.18.0 response has a significant compatibility difference:

| Address | Success field |
| --- | --- |
| Ordinary transparent or EX | `"isvalid": true` |
| Spark | **`"isvalidSpark": true`**; `isvalid` is absent |
| Invalid address or wrong network | `"isvalid": false` |

Accept a supported destination only when `isvalid` **or** `isvalidSpark` is explicitly `true`. `ismine` reports ownership by the local wallet; it is not a requirement for a customer's withdrawal address. Spark validation does not provide a conventional `scriptPubKey`.

## Deposits and accounting

### Transparent and EX deposits

Use wallet RPCs such as:

```sh
firo-cli listsinceblock
firo-cli listsinceblock "<SAVED_BLOCK_HASH>"
firo-cli gettransaction "<TXID>"
firo-cli listunspent
```

Process incoming `receive` entries for your assigned deposit addresses. Track each output by **`(txid, vout)`**, so repeated polling or multiple outputs in one transaction cannot double-credit a customer. Persist `lastblock` only after processing the response successfully. `listsinceblock` can include unconfirmed entries; its `target_confirmations` argument controls the returned block marker, **not a minimum-confirmation filter**. Apply your crediting policy to each transaction explicitly.

Recheck pending deposits with `gettransaction`. Reject conflicted entries (`confirmations < 0`), and reconcile previously seen transactions if the chain changes. Notifications can trigger a poll, but should not replace durable transaction reconciliation. Use your own node as the accounting source; explorers are useful for support and independent checks.

### Spark deposits

A Spark address is not present as a searchable destination on the public blockchain. A transparent-only address indexer cannot account for Spark deposits. Run the receiving Spark wallet and retain its keys and address records.

Useful RPCs include:

```sh
firo-cli listsparkmints
firo-cli getsparkcoinaddr "<TXID>"
firo-cli getsparkbalance
firo-cli getsparkaddressbalance "<SPARK_ADDRESS>"
```

`listsparkmints` lists received Spark coins, including spent ones, with `txid`, `nHeight`, `lTagHash`, `isUsed`, `amount` and other fields. Persist the coin identity (`lTagHash`) and transaction ID; a single transaction can contain multiple Spark coins. `getsparkcoinaddr` returns the receiving address, memo and amount for each output recognized by your wallet in that transaction. Its array ordering is not an output identifier. Exclude wallet change and internal transfers when crediting customer deposits, and verify the transaction's inclusion and confirmations.

Do not calculate customer deposits from changes in the wallet balance or from only `listunspentsparkmints`: spending or sweeping funds changes those results. `listsparkmints` and `listunspentsparkmints` require an unlocked wallet. Test your scan, unlock, restart and restore workflow before enabling Spark deposits.

**Amount units differ between RPCs in v0.14.18.0:**

| RPC/result | Unit |
| --- | --- |
| Payment RPC amounts, `getbalance`, `gettotalbalance`, transaction `amount`, `listsparkmints[].amount`, `getsparkcoinaddr[].amount` | FIRO, up to 8 decimal places |
| `getsparkbalance` and `getsparkaddressbalance` balance fields | Integer base units; divide by **100,000,000** to display FIRO |

`getsparkbalance` returns `availableBalance`, `unconfirmedBalance` and `fullBalance`. `getsparkaddressbalance` currently returns the literal keys **`"availableBalance: "`, `"unconfirmedBalance: "`, `"fullBalance: "`**, including the colon and trailing space. Preserve these exact keys in your parser. A wallet's available balance is not an exchange confirmation policy. Use integer base units or exact decimal arithmetic in your ledger.

### Confirmations and ChainLocks

**ChainLocks provide block finality, allowing exchanges to assess a lower confirmation requirement than they would use for proof of work alone.** A masternode quorum signs a block; nodes enforcing a valid ChainLock reject competing chains that conflict with that block, even if they contain more accumulated proof of work. A later ChainLock also protects that block's ancestors. Mainnet currently uses a 400-member quorum with a 240-signature threshold. See the [ChainLocks overview](https://firo.org/2021/01/28/chainlocks-activated-mainnet.html) and [current implementation](https://github.com/firoorg/firo/blob/v0.14.18.0/src/llmq/quorums_chainlocks.cpp).

Check your own synchronized node:

```sh
firo-cli gettransaction "<DEPOSIT_TXID>"
firo-cli getblockheader "<DEPOSIT_BLOCK_HASH>"
```

Wallet transaction responses include `confirmations`, `blockhash`, `instantlock` and `chainlock`; `getblockheader` also reports `chainlock`. For a deposit, require confirmed inclusion in the active chain and check whether its block is protected. The node reports `chainlock: true` for a block covered by a later ChainLock as well as for the directly signed block. A block's age or confirmation count alone does not prove that it is ChainLocked.

Each exchange sets its own threshold. Examples of policies to evaluate are:

| Policy | Crediting condition | Trade-off |
| --- | --- | --- |
| Faster crediting | At least **1 confirmation** and **`chainlock: true`** | Uses ChainLock finality as soon as the deposit is included in a protected block. |
| Additional operational margin | An exchange-selected number of confirmations **and** `chainlock: true` | Adds time for monitoring and internal controls, at the cost of slower customer crediting. |
| ChainLock unavailable | Hold crediting, or apply a separately approved, more conservative confirmation policy | Ordinary confirmations do not provide the same quorum-backed finality; investigate persistent loss of ChainLocks. |

These are policy options, not a mandatory confirmation count. Choose thresholds based on deposit size, exposure, node health and your assessment of quorum and software risks. ChainLocks protect against proof-of-work reorganizations while their security assumptions hold; they do not eliminate custody, software or operational risk. Do not silently fall back to one confirmation when `chainlock` is false, missing or cannot be checked.

**ChainLocks and InstantSend are different:** `chainlock` protects a block and its history; `instantlock` describes a transaction lock and does not itself establish block inclusion. Keep any zero-confirmation InstantSend policy separate. Test your chosen policy with delayed/missing locks, RPC failures, node restarts and loss of peers before launch.

## Withdrawals

Keep transparent and Spark liquidity separate in your accounting: `getbalance` reports transparent funds, while `getsparkbalance` reports Spark funds. Use an unlocked wallet for spending, allow sufficient fees, and store the withdrawal request and resulting transaction ID(s) before marking the request complete.

The following examples use placeholders; replace them with validated addresses. Amounts are in FIRO.

### Spending transparent funds

Send to an ordinary transparent or EX destination:

```sh
firo-cli sendtoaddress "<TRANSPARENT_OR_EX_ADDRESS>" 1.0
```

For a Spark destination, explicitly mint to the recipient:

```sh
firo-cli mintspark '{"<SPARK_ADDRESS>":{"amount":"1.0","memo":""}}'
```

`mintspark` returns an **array of transaction IDs**; record every ID. This moves transparent funds into Spark for the recipient, but does not hide the transparent inputs or the public mint amount. v0.14.18.0 also supports the simple `sendtoaddress "<SPARK_ADDRESS>" 1.0` form using transparent funds.

### Spending Spark funds

Privately send to a Spark address:

```sh
firo-cli spendspark '{"<SPARK_ADDRESS>":{"amount":"1.0","memo":"","subtractFee":false}}'
```

Unshield to an ordinary transparent address:

```sh
firo-cli spendspark '{"<TRANSPARENT_ADDRESS>":{"amount":"1.0","subtractFee":false}}'
```

`spendspark` returns one transaction ID. The field is case-sensitive: **`subtractFee`** is required in each recipient object. `false` sends the stated amount and pays the fee separately. Unshielding makes the receiving transparent address and amount public. Do not supply an EX address to `spendspark`; use the two-transaction route described above.

Check `firo-cli help <command>` and the [Spark RPC reference](https://github.com/firoorg/firo/wiki/Spark-RPC-Commands) when integrating other payment or batching commands. Treat RPC timeouts as an unknown outcome: reconcile the wallet and transaction state before retrying, because payment RPCs are not idempotent. Track broadcast and confirmation after an RPC returns a transaction ID.

## Economics

The [2024 tokenomics change](https://firo.org/2024/09/01/finalized-tokenomics-2024.html) replaced the old four-year halving schedule:

- Current block subsidy: **6.25 FIRO**.
- Masternodes: **70% / 4.375 FIRO**.
- Miners: **5% / 0.3125 FIRO**.
- Development fund: **15% / 0.9375 FIRO**.
- Community fund: **10% / 0.625 FIRO**.
- The initial issuance target is approximately **21.4 million FIRO**, followed by perpetual tail emission of **1 FIRO per block**. **21.4 million is not a permanent maximum supply.**

These amounts describe subsidy distribution, excluding transaction fees. Use the current consensus rules for emission calculations, rather than the former halving schedule.

## Explorers, references and support

- [Firo explorer](https://explorer.firo.org)
- [Firo Blockbook](https://blockbook.firo.org)
- [Current exchanges and swap services](https://firo.org/get-firo/buy-firo/)
- [Exchange Addresses](https://github.com/firoorg/firo/wiki/Exchange-Addresses)
- [Spark RPC Commands](https://github.com/firoorg/firo/wiki/Spark-RPC-Commands)
- [Wallet RPC implementation](https://github.com/firoorg/firo/blob/v0.14.18.0/src/wallet/rpcwallet.cpp), [address validation](https://github.com/firoorg/firo/blob/v0.14.18.0/src/rpc/misc.cpp), and [output scripts](https://github.com/firoorg/firo/blob/v0.14.18.0/src/script/standard.cpp)
- Integration contacts: **reuben@firo.org** and **poramin@firo.org**.

Contact the integration team for onboarding, test funds and upgrade coordination. Public explorers cannot show the private recipient address or amount of a Spark-to-Spark payment; use wallet-derived records when investigating those transfers.
