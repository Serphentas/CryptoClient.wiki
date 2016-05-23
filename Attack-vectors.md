While most cryptographic primitives are themselves secure (i.e. not flawed by design), their implementation may be. That is, any system or protocol that uses these cryptographic primitives may be prone to an attack, depending on how is uses them.

However, in the case of AES w/ GCM, there is an attack vector that cannot be eliminated if some rules are not followed (independent from the implementation). In particular, there should not be any two encryption jobs that use the same key:nonce pair (general rule for stream ciphers). Such reuse allows an attacker to do ciphertext forgery, leading to a catastrophic failure of the whole cryptosystem.

As required in the [original paper](http://csrc.nist.gov/publications/nistpubs/800-38D/SP-800-38D.pdf) on page 18

>the probability that the authenticated encryption ever will be invoked with the same IV and the same key on two (or more) distinct sets of input data shall be no greater than 2^-32.

According to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme), the probability of such an event is way below the threshold.

For crypto nerds and the most curious users out there, we have defined the different possible attacks against the client and calculated the probability of success in each case.

### Reminder:
At some point, any cryptosystem relies on a user-provided password. In most cases this is the weakest link in the chain, thus the easiest target. As such, a cryptosystem is only as secure as the user password.

### Attack goal

Note: we assume that the attacker has an access to all the encrypted files

#### Recovering the user password

Let C be the ciphertext of P, according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme).

Then,

`Ǝ K1 : KDF(pw, S1, K1_KDF_N, 32)`

which would allow proper decryption of E(K1, S1, R). As S1 is known, the attacker has two choices:

* iterate through the whole keyspace, i.e. 2^256,
* guess the right password.

In the first case, assuming the key is found halfway through the lookup, the probability of success is equal to 2^-255.

In the second case, assuming n bits of password entropy and that the right password is found halfway through, the attack will need to make 2^(n-1) trials. Each password guess has to be fed into scrypt, which uses `128*K1_KDF_N*8` bytes of RAM. Using the default values of N=21, this equals to 2GiB and an approximate derivation time of 7 seconds (~10 seconds with a i7 990X @ 4.2GHz w/ 32GiB DDR3 @ 1800 9-9-9-24).

Assuming the attacker has the ability to buy the following system:
* SuperMicro 2048U-RTR4
* 4x Xeon® E5-4669

then he/she would be able to compute `(18*2*4)-1=143` hashes at a time, per node. We multiply the number of cores by 2 because of hyper-threading and by 4 because there are 4 sockets, and we reserve one core for the OS it the server might be running. Since a standard scrypt derivation needs 2GiB of RAM, the system needs at least `143*2=286`GiB.

Using the ThinkMate© website as a reference, the base system would cost around 41K USD according to this [build](http://www.thinkmate.com/system/ultra-superserver-2048u-rtr4/147642). The Tianhe-2 supercomputer has 16K nodes, according to [Wikipedia](https://en.wikipedia.org/wiki/Tianhe-2). If the attacker wants to buy this many nodes, it would cost him/her `16000*41000=656` trillion USD (without taking all the other costs into account, such as location, staff, installation, maintenance, cooling, power, etc.).

With this installation, the attacker can perform `16000*143=2288000` hashes at a time. Each hash takes about 7 seconds, so to find the right password it would take `(7*2^39)/(2288000)=~1681945` seconds. This translates into about 19 days. Thus, at attacker can successfully recover the user password in 19 days, provided he/she has 656 trillion USD at disposal. Some social exploitation skills may also be needed in order to convince wealthy investors.

Should the attacker have more patience,