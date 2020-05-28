## **This guide is a work in progress and will be finalised shortly before release.**

Zcoin version Zcoin version 14 introduces Deterministic Znodes.

## Preparing for migration

Legacy Znodes can be registered as Deterministic Znodes with this command:

`protx register "collateralHash" collateralIndex "ipAndPort" "ownerAddress" "operatorPubKey" "votingAddress" "operatorReward" "payoutAddress" "feeSourceAddress"`

It is highly advisable to prepare the following information beforehand in order to make the registration process as pain-free as possible:

### `collateralHash`, `collateralIndex`, `ipAndPort`

If you have any existing Znode, these information can be obtained from your `znode.conf`

### `ownerAddress`, `votingAddress`

An new, unused address for every Znode you have. You must own this address.

If you have five Znodes, you need five new ownerAddress. These addresses must not contain any coins nor are they to be used for any other purpose. 

They can be generated in the Receive tab of your wallet or the `getnewaddress` command in the Debug Console.

**Do not reuse this address as your payoutAddress.**

### `feeSourceAddress`

An address with funds in it to pay the transaction fee for the Provider Register Transaction (protx). 

If this is not specified, it default to using the payout address. If the payout address does not have sufficient balance to pay the transaction fee, you will be unable to register your Znode.

**Ensure that the Zcoin address used has sufficient balance to pay the transaction fee.**

### `operatorPubKey`, `operatorKey`

A BLS secret/public key pair for every Znode you have.

This replaces the `znodeprivkey=` line for Legacy Znodes. During the transition period, do not delete the `znodeprivkey` line in the zcoin.conf. A future update will take care of it.

If you are using a Znode hosting provider your provider might provide you with the `operatorPubKey` (public) to use in the prootx command, or ask you to generate them and send the `operatorKey` (secret) to them.

Place the secret key in your Znode's zcoin.conf file as `znodeblskey=operatorKey`. 

**Do not reveal your BLS private key as it can be used to stop your Znode!**

They can be generated with the `bls generate` command in the Debug Console.

```
bls generate

{
  "secret": "3235bae58e1b46653ee6fd457018c3756797b3b2b5306734873b4a39d9cb8a5f",
  "public": "8446344bbad6354b924e32b8432ceab32066c40524d95c52e28c1fe30990661ff72b707626339507a3ec43dc28b4e022"
}
```

### `operatorReward`

Portion of the Znode reward to be paid to the operator, in percentage (0.00 to 100.00). Set to 0 if you are hosting your own Znode. If you already have an external payment or subscription method with your Znode hosting provider, they will most likely ask you to set this to 0.

Operators will need to set the `operatorPayoutAddress` with the `protx update_service` command to receive the Znode reward portion, otherwise it gives everything to the owner.

**The operator reward percentage cannot be changed, so make sure you are very certain about paying your operator!**

### `payoutAddress`

The Zcoin address to use for Znode reward payments. It can be your own address or a third party's. In legacy Znodes, this is the same address as your collateral.

**Do not use your ownerAddress/votingAddress as a payoutAddress. It will not work.**

## Registering your Znode

To migrate your Znode to the Deterministic Znode system, use the following command:

`protx register "collateralHash" collateralIndex "ipAndPort" "ownerAddress" "operatorPubKey" "votingAddress" "operatorReward" "payoutAddress" "feeSourceAddress"`

### Example 1: Self-hosted Znode

```
# znode.conf
Legacy01 207.148.122.12:8168 7EDVXuXszTFLiUif538HhDVvpxhw7gYkGH1w2fkXgCXUW158Wiz 4950f88867b69760d3cd7c1f53531340f6723eb8f7d7f00730abfa12c5fe10e0 0
```

We can migrate the self-hosted Znode in the above znode.conf to a Deterministic Znode with **zero `operatorReward`** and the **transaction fee taken from `payoutAddress`** using the following command:

```
protx register "4950f88867b69760d3cd7c1f53531340f6723eb8f7d7f00730abfa12c5fe10e0" "0" "207.148.122.12:8168" "TRVDAxJwaZYFfmti4aTeKCByz1jbMq8Jy4" "995b3e1e2a65ce960a8cc7d305c5914b7f60e888c338c1f3317efbdcac58e82ecc110315ce03f49d9d387ff35c2796ad" "" "0" "TEZ8M8Fgp8h4HvUjXtjz3krYraRtySiXdw" ""
```

where

```
collateralHash: 4950f88867b69760d3cd7c1f53531340f6723eb8f7d7f00730abfa12c5fe10e0
collateralIndex: 0
ipAndPort: 207.148.122.12:8168
ownerAddress: TRVDAxJwaZYFfmti4aTeKCByz1jbMq8Jy4
votingAddress: "" (defaults to ownerAddress)
operatorReward: 0
payoutAddress: TEZ8M8Fgp8h4HvUjXtjz3krYraRtySiXdw
feeSourceAddress: "" (defaults to taking the fee from the payout address)
```

### Example 2: Znode on a hosting service

We can use a similar command to register a Znode that is being hosted by a Znode providers. **ipAndPort field is left empty** as the provider will perform another protx command on their side. The **operatorPubKey is provided by your provider.**

```
protx register "67234c08bfa93b0317df14fa6d3269703bbbf1130382c6929ede2525c0d47f23" "0" "" "TTPMVZEpucRkc6bEuQAQenbeVnkA2zF8nY" "8ddd4aa99b6f766059c4653d3cee2a6a75b4888cb23e1cc34af0a16e479d5b16df695a2042478d155ac23aa9c9bc4bcd" "" "0" "TX7Wgd9b7TuHBnDS3j9isUKcmrANgL2qP2"
```

## Common protx commands

Use this command to **register a Znode on the network**. You can leave the IP and port section empty ("") and update it later with the `protx update_service` command. VotingAddress is not used for Znodes so leave it empty (""):

`protx register "collateralHash" collateralIndex "ipAndPort" "ownerAddress" "operatorPubKey" "votingAddress" operatorReward "payoutAddress" "feeSourceAddress"`

Use this command to **update your IP address** or to start a PoSe-banned Znode:

`protx update_service "proTxHash" "ipAndPort" "operatorKey" ("operatorPayoutAddress" "feeSourceAddress" )`

Use this command to **update the operator public key or payout address**. VotingAddress is not used for Znodes so leave it empty (""):

`protx update_registrar "proTxHash" "operatorPubKey" "votingAddress" "payoutAddress" ( "feeSourceAddress" )`

Use this command to **revoke the operator key for the Znode**. This will set the IP address of the Znode to empty and send the Znode into PoSe-banned state. Znode hosters can use this command to stop providing service to the Znode owner:

`protx revoke "proTxHash" "operatorKey" ( reason "feeSourceAddress")`

## FAQ

**How do I change the IP address of my Znode?**

Use the `protx update_service` command.

**Can I set the payout address to my collateral address?**

Yes, you can.

**My Znode is in PoSe banned status. I have fixed the problem on the Znode, how do I start it again?**

Use the `protx update_service` command.

**Can you revoke another Znode if you know the operator private key?**

Yes. For this reason, keep your operator private key safe.

**Can I reuse my BLS keypair from my old defunct node?**

You cannot reuse your old BLS keypair. Generate a new pair.

## Revoke reason table
You can use the following table for the `reason` field in the  `protx revoke` command.

| Reason Value | Reason |
| --- | --- |
| 0 | Not Specified |
| 1 | Termination of Service |
| 2 | Compromised Keys |
| 3 | Change of Keys (Not compromised) |