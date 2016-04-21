**draft**

While most cryptographic algorithms are themselves secure (i.e. not flawed by design), their implementation may be. That is, any system or protocol that uses these cryptographic primitives may be prone to an attack, depending on how is uses them.

However, in the case of AES w/ GCM, there is an attack vector that cannot be eliminated if some rules are not followed (independent from the implementation). In particular, there should not be any two encryption jobs that use the same key:nonce pair. Such reuse allows an attacker to do ciphertext forgery, leading to a catastrophic failure of the whole cryptosystem.

As required in the [original paper](http://csrc.nist.gov/publications/nistpubs/800-38D/SP-800-38D.pdf) on page 18, "the probability that the authenticated encryption ever will be invoked with the same IV and the same key on two (or more) distinct sets of input data shall be no greater than 2^-32." According to the [encryption scheme](https://github.com/Serphentas/CryptoClient/wiki/Encryption-scheme), the probability of such an event is equal to

![eq](http://www.sciweavers.org/tex2img.php?eq=p%28sameIV%29%20%2A%20p%28sameKey%29%20%3D%202%5E%7B-2048%7D%2A2%5E%7B-2048%7D%2A2%5E%7B-1024%7D%2A2%5E%7B-2048%7D%2A2%5E%7B-1024%7D%20%5Csimeq%209.18%5E%7B-2467%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0).