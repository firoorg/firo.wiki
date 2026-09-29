Firo supports transparent transactions and optional private transactions through Lelantus Spark. **Firo's transparent addresses work like Bitcoin addresses**, with publicly visible balances and transaction histories. Transparent transfers record their inputs, outputs and amounts on the blockchain. An exchange can accept deposits, hold funds and process withdrawals entirely through Firo's transparent transaction system, without offering Spark deposits or withdrawals.

Exchange Addresses (EX addresses) are transparent addresses intended for **use only by exchanges** that require deposits funded by transparent inputs. They serve a similar purpose to [Zcash's TEX addresses](https://zips.z.cash/zip-0320). For deposits to EX addresses, **the deposit amount, destination and funding outputs are publicly inspectable on the blockchain**. They are not meant for use by regular users nor should users be creating exchange addresses.

These addresses are **unable to accept Lelantus, Lelantus Spark spends, coinbase transactions and masternode rewards** directly. Exchange addresses can only directly receive funds from other transparent addresses or exchange addresses. Firo's network validation rules prevent direct Spark payments to EX addresses.

EX addresses can be derived from existing transparent P2PKH addresses, simplifying migration by allowing exchanges to retain their existing private keys and customer associations. See the example below and the [exchange integration guide](https://github.com/firoorg/firo/wiki/Information-for-Exchanges).

EX addresses are **native Firo addresses**. For rsFIRO tokens on Ethereum and BNB Smart Chain, see [rsFIRO network and integration details](https://github.com/firoorg/firo/wiki/Information-for-Exchanges#rsfiro-on-ethereum-and-bnb-smart-chain).

This address type was developed together after discussion with exchanges who were subject to MiCA rules and/or US regulatory pressure.

# Generating a new exchange address
`getnewexchangeaddress`

Returns a new, unused exchange address.

# Generating an exchange address for an existing transparent address

To derive an EX address from an existing transparent P2PKH address, pass that address to `getnewexchangeaddress`. The EX address shares the same private key, so an exchange that controls the existing key can use it for the new EX address. This does not prevent a user from still sending to the old address.

Example:

`getnewexchangeaddress aJtPAs49k2RYonsUoY9SGgmpzv4awdPfVP`

Output:

`EXXYdhSMM9Em5Z3kzdUWeUm2vFMNyXFSAEE9`

The result should be the same when the command is repeated.