Zcoin uses RSA 2048 parameters generated 25 years ago from the [RSA Factoring Challenge](https://en.wikipedia.org/wiki/RSA_Factoring_Challenge). At projected computing capacity, it will be safe to use for many more decades. By then, Zcoin can port its parameters to a new cryptographic scheme. 

Admittedly, the RSA has not been a great company in recent years, with [revelations](http://www.reuters.com/article/us-usa-security-nsa-rsa-idUSBREA2U0TY20140331) that RSA has collaborated with NSA to weaken cryptographic protocols. But these keys were generated in 1991 as part of an academic endeavor to learn about the difficulty of factoring numbers, early in the RSA days when the creators of the RSA algorithm still had a high amount of control over their company. 

Furthermore, there is a strong mitigating factor in the unlikely scenario of a compromised Zcoin setup: because output values are unencrypted by default, everybody can still audit the full Zcoin money supply to ensure that no one is secretly creating coins.

Below is an explanation of how these RSA 2048 parameters were generated:

The RSA challenge numbers were generated using a secure process that guarantees that the factors of each number cannot be obtained by any method other than factoring the published value. No one, not even RSA Laboratories, knows the factors of any of the challenge numbers.

The generation took place on a Compaq laptop PC with no network connection of any kind. The process proceeded as follows:

* First, 30,000 random bytes were generated using a ComScire QNG hardware random number generator, attached to the laptop's parallel port.
* The random bytes were used as the seed values for the B_GenerateKeyPair function, in version 4.0 of the RSA BSAFE library. The private portion of the generated keypair was discarded. The public portion was exported, in DER format to a disk file.
* The moduli were extracted from the DER files and converted to decimal for posting on the Web page.
* The laptop's hard drive was destroyed.
