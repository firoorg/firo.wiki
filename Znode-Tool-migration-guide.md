## Setup
Before starting, go to `File -> Settings`. In the Miscellaneous tab, select your Hardware Wallet type and click on OK.
If you are running Znode Tool with a local node, also check the connection to the local node under the Dash network tab.

If you already have Znodes in your Znode Tool configuration, you can skip to Step 3.

### Step 1
Click on New. Leave all `User Role` checked. Fill in the name, IP address and port of the Znode.

### Step 2
Unlock your hardware wallet and click `Locate Collateral`, select the relevant TX and click Apply.
The collateral address, collateral TX hash, and index should now be filled in automatically.
If you already have the information above, you can fill them in manually to make the process faster.

### Step 3
Click on `Register Znode`.

Set a payout address for this Znode. If you have filled in the Collateral Address earlier, it should appear here.

Set operator reward (0% by default). If you are unsure, leave it at default as this cannot be changed later.

Owner private key, operator private key, and voting private key are generated from your hardware wallet. 

If your Znode host provided you with an operator public key, click on `Use Pubkey` and enter the provided operator public key.

Click on Continue.

### Step 4
Remote Zcoin RPC node (automatic method)
Your own Zcoin-Qt wallet (manual method)

Choose a method to submit the ProRegTx. If unsure, select `Remote Zcoin RPC node`. Choose the manual method if you have a Zcoin wallet running on the same machine and have sufficient Zcoin to create the transaction.

Once you have made your selection, click on Continue.

#### 4.1 Remote/automatic

Wait until `Preparing a ProRegTx transaction on a remote node` says Success. After that, you will be prompted to confirm the transaction on hardware wallet. Please do so to continue.

#### 4.2 Local/manual

On your Zcoin wallet, open the Debug Console and enter `listaddressbalances 0.01`. Choose an address with Zcoin in it to fund the ProRegTx. Copy the address to Section 1 'Enter funding address' box.

Some text will appear in the Section 2. Copy the command to the wallet's Debug Console and press Enter.

Now copy the output of the above command from the wallet's Debug Console to the text box in Section 3. Make sure that everything from the first `{` to the `}` is copied. Click on the 'Sign message with hardware wallet' and confirm the transaction on your hardware wallet.

Once the above is done, new text will appear in the Section 4 box. Copy it to the wallet's Debug Console and execute. 

A transaction ID will result from the above command. Copy and paste it into the text box in Section 5 and click on Continue.

### Step 5

Congratulations, you have registered your deterministic Znode. If you set the operator private key yourself, you will be prompted to add it to the zcoin.conf on the Znode. Click on Close to close the window and return to the main Znode Tool window.

Click on the Save icon to save your Znode information. Click on New to add and register another Znode.