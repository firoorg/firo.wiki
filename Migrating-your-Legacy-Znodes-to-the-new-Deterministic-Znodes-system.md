## **This guide is a work in progress and will be finalized shortly before release.**

Zcoin version 14 introduces Deterministic Znodes.

# Preparing for migration

Before you migrate your legacy Znode to the Deterministic Znode system, you must prepare the following:

## `collateralHash`, `collateralIndex`, `ipAndPort`

If you have any existing Znode, these information can be obtained from your `znode.conf`

## `ownerAddress`, `votingAddress`

An new, unused address for every Znode you have. You must own this address.

If you have five Znodes, you need five new ownerAddress. These addresses must not contain any coins nor are they to be used for any other purpose. 

They can be generated in the Receive tab of your wallet or the `getnewaddress` command in the Debug Console.

As `votingAddress` is not used in Zcoin, you can set it to `""` and it will use the `ownerAddress`.

## `feeSourceAddress`

An address with funds in it to pay the transaction fee for the Provider Register Transaction (protx). 

If this is not specified, it will fund the transaction fee from the payout address. If the payout address does not have sufficient balance to pay the transaction fee, you will be unable to register your Znode.

## `operatorPubKey`, `operatorKey`

A BLS secret/public key pair for every Znode you have.

This replaces the `znodeprivkey=` line for Legacy Znodes. If you are using a Znode hosting provider your provider might provide you with the `operatorPubKey` (public) or ask you to generate them and send the `operatorKey` (secret) to them.

Place the secret key in your Znode's zcoin.conf file as `znodeblskey=operatorKey`

**Do not reveal your BLS private key as it can be used to stop your Znode!**

They can be generated with the `bls generate` command in the Debug Console.

```
bls generate

{
  "secret": "3235bae58e1b46653ee6fd457018c3756797b3b2b5306734873b4a39d9cb8a5f",
  "public": "8446344bbad6354b924e32b8432ceab32066c40524d95c52e28c1fe30990661ff72b707626339507a3ec43dc28b4e022"
}
```

## `operatorReward`

Portion of the Znode reward to be paid to the operator, in percentage (0.00 to 100.00). Set to 0 if you are hosting your own Znode. Check your Znode hosting provider's payment or subscription method before sharing it with them.

Operators will need to set an `operatorPayoutAddress` to receive the Znode reward portion, otherwise it gives everything to the owner.

**The operator reward percentage cannot be changed, so make sure you are very certain about paying your operator!**

## `payoutAddress`

The Zcoin address to use for Znode reward payments. It can be your own address or a third party's. In legacy Znodes, this is the same address as your collateral.

# Registering your Znode

To migrate your Znode to the Deterministic Znode system, use the following command:

`protx register "collateralHash" collateralIndex "ipAndPort" "ownerAddress" "operatorPubKey" "votingAddress" "operatorReward" "payoutAddress" "feeSourceAddress"`

The following example is for a self-hosted Znode with **zero `operatorReward`** and the **transaction fee taken from `payoutAddress`**:

```
protx register "ad5542728e249ac018aaf19a58e9d5e8b841b2555609e3a166748b258ac7bfce" "0" "207.148.122.12:8168" "TRVDAxJwaZYFfmti4aTeKCByz1jbMq8Jy4" "995b3e1e2a65ce960a8cc7d305c5914b7f60e888c338c1f3317efbdcac58e82ecc110315ce03f49d9d387ff35c2796ad" "" "0" "TEZ8M8Fgp8h4HvUjXtjz3krYraRtySiXdw" ""
```

registering if your znode is hosted by other

# Common protx commands

Use this command to **register a Znode on the network**. You can leave the IP and port section empty ("") and update it later with the `protx update_service` command. VotingAddress is not used for Znodes so leave it empty ("").

`protx register "collateralHash" collateralIndex "ipAndPort" "ownerAddress" "operatorPubKey" "votingAddress" operatorReward "payoutAddress" "feeSourceAddress"`

Use this command to **update your IP address** or to start a PoSe-banned Znode.

`protx update_service "proTxHash" "ipAndPort" "operatorKey" ("operatorPayoutAddress" "feeSourceAddress" )`

Use this command to **update the operator public key or payout address**. VotingAddress is not used for Znodes so leave it empty ("").

`protx update_registrar "proTxHash" "operatorPubKey" "votingAddress" "payoutAddress" ( "feeSourceAddress" )`

Use this command to **revoke the operator key for the Znode**. This will set the IP address of the Znode to empty and send the Znode into PoSe-banned state. Znode hosters can use this command to stop providing service to the Znode owner.

`protx revoke "proTxHash" "operatorKey" ( reason "feeSourceAddress")`

# FAQ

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
