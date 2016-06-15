## Table of contents
* [Introduction](#introduction)
* [Reminder on cryptosystems](#reminder-on-cryptosystems)
* [Attack goal](#attack-goal)
    * [Recovering the encryption password](#recovering-the-encryption-password)
    * [Recovering K2 to decrypt C](#recovering-k2-to-decrypt-c)
    * [Exploiting key:nonce reuse](#exploiting-keynonce-reuse)
        * [key:nonce reuse for K1 and N1](#keynonce-reuse-for-k1-and-n1)
        * [simultaneous key:nonce reuse for K1 and N1](#simultaneous-keynonce-reuse-for-k1-and-n1)
        * [key:nonce reuse for K2 and N2](#keynonce-reuse-for-k2-and-n2)
        * [simultaneous key:nonce reuse for K2 and N2](#simultaneous-keynonce-reuse-for-k2-and-n2)

### Introduction

While most cryptographic primitives are themselves secure (i.e. not flawed by design), their implementations may be. That is, any system or protocol that employs these cryptographic primitives may be prone to an attack, depending on how is uses them.

However, in the case of AES w/ GCM, there is an attack vector that cannot be eliminated if some rules are not followed (independent from the implementation). In particular, there should not be any two encryption jobs that use the same key:nonce pair (general rule for stream ciphers). Such reuse allows an attacker to do ciphertext forgery, leading to a catastrophic failure of the whole cryptosystem.

As required in the [original GCM whitepaper](http://csrc.nist.gov/publications/nistpubs/800-38D/SP-800-38D.pdf) on page 18

>the probability that the authenticated encryption ever will be invoked with the same IV and the same key on two (or more) distinct sets of input data shall be no greater than 2^-32.

According to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme), the probability of such an event is way below the threshold.

For crypto nerds and the most curious users out there, we have defined the different possible attacks against the client and calculated the probability of success in each case.

### Reminder on cryptosystems
At some point, any cryptosystem relies on a user-provided password. In most cases, this is the weakest link in the security chain, thus the easiest target. As such, a cryptosystem is only as secure as the user password regardless of the underlying cryptographic primitives (except if these are weaker).

### Attack goal

In the following examples, we assume that the attacker has an access to all the encrypted files.

#### Recovering the encryption password

Let C be the ciphertext of P, according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme).

Then,

`Ǝ K1 : KDF(pw, S1, K1_KDF_N, 32)`

which would allow proper decryption of E(K1, S1, R). As S1 is known, the attacker has two choices:

* iterate through the whole keyspace, i.e. 2^256,
* guess the right password.

In the first case, assuming the key is found halfway through the lookup, the probability of success is equal to 2^-255.

In the second case, assuming n bits of password entropy and that the right password is found halfway through the lookup, the attacker will need to make 2^(n-1) trials. Each password guess has to be fed into scrypt, which uses `128*K1_KDF_N*8` bytes of RAM. Using the default values of N=21, this equals to 2GiB and an approximate derivation time of 7 seconds (~10 seconds with an Intel i7 990X @ 4.2GHz w/ 24GiB DDR3 @ 1800 9-9-9-24).

Assuming the attacker has the ability to buy the following system:
* [SuperMicro 2048U-RTR4](http://www.supermicro.com/products/system/2U/2048/SYS-2048U-RTR4.cfm)
* 4x [Xeon® E5-4669](http://ark.intel.com/products/85766/Intel-Xeon-Processor-E5-4669-v3-45M-Cache-2_10-GHz)

then he/she would be able to compute `(18*2*4)-1=143` hashes at a time, per node. We multiply the number of cores by 2 because of hyper-threading and by 4 because there are 4 sockets, and we reserve one core for the OS. Since a standard scrypt derivation needs 2GiB of RAM, the system needs at least `143*2=286`GiB.

Using the ThinkMate© website as a reference, the base system would cost around 41K USD according to this [build](http://www.thinkmate.com/system/ultra-superserver-2048u-rtr4/147642). The Tianhe-2 supercomputer has 16K nodes, according to [Wikipedia](https://en.wikipedia.org/wiki/Tianhe-2). If the attacker wants to buy this many nodes, it would cost him/her `16000*41000=656` million USD. Factoring other costs, such as housing, staff, installation, maintenance, cooling and power, we estimate a 25% increase which translates into 820 million USD.

With this installation, the attacker can perform `16000*143=2288000` hashes at a time. Each hash takes about 7 seconds. Assuming a low entropy of 40 bits according to [this study](http://research.microsoft.com/pubs/74164/www2007.pdf), finding the right password would take `(7*2^39)/2288000=~1681945` seconds. This translates into about 19 days. Thus, at attacker can successfully recover the user password in 19 days, provided he/she has 820 million USD at disposal.

An alternative configuration would use [TILE-Gx72™](https://www.mellanox.com/page/products_dyn?product_family=238) processors, which have 72 cores. Assuming a 4-way node, the cracking speed would be double but the amount of RAM needed would also double, thus make the whole operation more expensive.

Should the attacker have more patience, if he/she an annual budget of 10 billion USD (i.e. the NSA budget according to [Wikipedia](https://en.wikipedia.org/wiki/NSA)), then in five years it would be possible to buy `50e9/41e3=1219512` servers. With this capacity, the cracking speed is of 174390216 hashes/7sec. Thus, it would take `(7*2^39)/174390216=22067` seconds, i.e. 6 hours per password.

The two previous cases assume a very low entropy password. Any user who is concerned about the security of his/her files will have to use a strong password. If we consider an entropy of 80 bits, the first setup would need `(7⋅2^80)/1681945=5031365911074621478` seconds, i.e. 159543566434 years. The second one would require `(7⋅2^80)/174390216=48526121082976376` seconds, i.e. 1538753205 years.

All in all, the resistance against brute-force attack is tightly related to the strength of the password. For most people, assuming they use low entropy passwords, there might be a risk of password recovery. By simple choosing a strong password, the probability of such an event happening drops significantly.

#### Recovering K2 to decrypt C


Let C be the ciphertext of P, according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme).

Then,

`Ǝ K2 : KDF(R, S2, K2_KDF_N, 32)`

which would allow proper decryption of E(K2, S2, P). As S2 is known, the attacker has two choices:

* iterate through the whole keyspace, i.e. 2^256,
* find the right R.

In the first case, assuming the key is found halfway through the lookup, the probability of success is equal to 2^-255.

In the second case, since R is a 512 bits random value, we may observe collisions after 2^(512/2)=2^256 encryption jobs. As such, the probability of encountering the same R ever is of 2^-256. Assuming we find the right value halfway through the lookup, the probability of success is equal to 2^-255. Each guess has to be fed into scrypt first, which needs `128*2^19*8=512` MiB of RAM using the default values.

Hence, it is more expensive to crack R directly that iterating through the whole keyspace, due to the hardware requirements of an exhaustive search of R.

#### Exploiting key:nonce reuse

An attacker may use key:nonce reuses to forge fake ciphertexts and trick a user to enter his/her password to decrypt the fake encrypted file. He/she wouldn't notice anything strange, as the GCM authentication is broken in this case, but the attacker would be given the encryption password and thus be able to decrypt all this user's files.

##### key:nonce reuse for K1 and N1

Let C be the ciphertext of P and C' the ciphertext of P', according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme).

Then, provided the two users share the same encryption password,

`p(K1=K1' ∩ N1=N1') = p(S1=S1')*0=0`

thus proving it is impossible for two encryption jobs to share the same key:nonce pair, as the nonce is time-based. However, there might exist what we call [simultaneous collisions](#simultaneous-keynonce-reuse-for-k1-and-n1).

##### simultaneous key:nonce reuse for K1 and N1

Let C be the ciphertext of P and C' the ciphertext of P', according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme). Let N1=N1', i.e. the two encryption jobs happen at the exact same time (Unix epoch seconds).

Then, provided the two users share the same encryption password,

`p(K1=K1') = p(S1=S1') = 2^-512`

but since S2 is random, we expect a collision after 2^-256 encryption jobs. Hence, the probability of ever having a key:nonce reuse for K1 and N1 is 2^-256.

If we take a more rational approach at the problem, we're trying to find out the probability of two (or more) distinct instances of the client (software-wise) getting the exact same 512 bits seed at the exact same time. Even if the two instances are running from the same machine, that would mean the CSPRNG's output is rather deterministic instead of being (pseudo)random. In this case, it would be wiser to worry about the host's RNG being compromised.

##### key:nonce reuse for K2 and N2

Let C be the ciphertext of P and C' the ciphertext of P', according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme).

Then, provided the two users share the same encryption password,

`p(K2=K2' ∩ N2=N2') = p(R=R')*p(S2=S2')*0=0`

thus proving it is impossible for two encryption jobs to share the same key:nonce pair, as the nonce is time-based. However, there might exist what we call [simultaneous collisions](#simultaneous-keynonce-reuse-for-k2-and-n2).

##### simultaneous key:nonce reuse for K2 and N2

Let C be the ciphertext of P and C' the ciphertext of P', according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme). Let N2=N2', i.e. the two encryption jobs happen at the exact same time (Unix epoch seconds).

Then, provided the two users share the same encryption password,

`p(K2=K2') = p(R=R')*p(S2=S2') = 2^-512*2^-512=2^-1024`

but since R and S2 are random, we expect a collision after 2^-512 encryption jobs. Hence, the probability of ever having a key:nonce reuse for K1 and N1 is 2^-512.

If we take a more rational approach at the problem, we're trying to find out the probability of two (or more) distinct instances of the client (software-wise) getting the exact same 512 bits seeds at the exact same time. Even if the two instances are running from the same machine, that would mean the CSPRNG's output is rather deterministic instead of being (pseudo)random. In this case, it would be wiser to worry about the host's RNG being compromised.