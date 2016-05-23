Let C be the ciphertext of P, according to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme).

Then,

`Ǝ K1 : KDF(pw, S1, K1_KDF_N, 32)`

which would allow proper decryption of E(K1, S1, R). As S1 is known, the attacker has two choices:

* iterate through the whole keyspace, i.e. 2^256,
* guess the right password.

In the first case, assuming the key is found halfway through the lookup, the probability of success is equal to 2^-255.

In the second case, assuming n bits of password entropy and that the right password is found halfway through, the attack will need to make 2^(n-1) trials. Each password guess has to be fed into scrypt, which uses `128*K1_KDF_N*8` bytes of RAM. Using the default values of N=21, this equals to 2GiB and an approximate derivation time of 7 seconds (~10 seconds with a i7 990X @ 4.2GHz w/ 32GiB DDR3 @ 1800 9-9-9-24).

Assuming the attacker has the ability to buy the following system:
* [SuperMicro 2048U-RTR4](http://www.supermicro.com/products/system/2U/2048/SYS-2048U-RTR4.cfm)
* 4x [Xeon® E5-4669](http://ark.intel.com/products/85766/Intel-Xeon-Processor-E5-4669-v3-45M-Cache-2_10-GHz)

then he/she would be able to compute `(18*2*4)-1=143` hashes at a time, per node. We multiply the number of cores by 2 because of hyper-threading and by 4 because there are 4 sockets, and we reserve one core for the OS it the server might be running. Since a standard scrypt derivation needs 2GiB of RAM, the system needs at least `143*2=286`GiB.

Using the ThinkMate© website as a reference, the base system would cost around 41K USD according to this [build](http://www.thinkmate.com/system/ultra-superserver-2048u-rtr4/147642). The Tianhe-2 supercomputer has 16K nodes, according to [Wikipedia](https://en.wikipedia.org/wiki/Tianhe-2). If the attacker wants to buy this many nodes, it would cost him/her `16000*41000=656` million USD (without taking all the other costs into account, such as location, staff, installation, maintenance, cooling, power, etc.).

With this installation, the attacker can perform `16000*143=2288000` hashes at a time. Each hash takes about 7 seconds. Assuming a low entropy of 40 bits according to [this study](http://research.microsoft.com/pubs/74164/www2007.pdf), finding the right password would take `(7*2^39)/(2288000)=~1681945` seconds. This translates into about 19 days. Thus, at attacker can successfully recover the user password in 19 days, provided he/she has 656 million USD at disposal.

An alternative configuration would use [TILE-Gx72™](https://www.mellanox.com/page/products_dyn?product_family=238) processors, which have 72 cores. Assuming a 4-way node, the cracking speed would be double but the amount of RAM needed would also double, thus make the whole operation more expensive.

Should the attacker have more patience, if he/she an annual budget of 10 billion USD (i.e. the NSA budget according to [Wikipedia](https://en.wikipedia.org/wiki/NSA)), then in five years it would be possible to buy `50e9/41e3=1219512` servers. With this capacity, the cracking speed is of 174390216 hashes/7sec. Thus, it would take `(7*2^39)/174390216=22067` seconds, i.e. 6 hours per password.

If we consider an entropy of 80 bits, the first setup would need `(7⋅2^80)/1681945=5031365911074621478` seconds, i.e. 159543566434 years. The second one would require `(7⋅2^80)/174390216=48526121082976376` seconds, i.e. 1538753205 years.

All in all, the resistance against brute-force attack is tightly related to the strength of the password. For most people, assuming they use low entropy passwords, there might be a risk of password recovery. By simple choosing a strong password, the probability of such an event happening drops significantly.