## Table of contents
* [Introduction](#introduction)
* [Notation](#notation)
* [Cryptographic constants](#cryptographic-constants)
* [Encryption](#encryption)
    * [v00](#v00)
* [Decryption](#decryption)
    * [v00](#v00-1)

### Introduction

The client is responsible for encrypting and decrypting files as they are sent and received. The encryption scheme is defined here.

As there might be other schemes in the future, each file carries a version byte. It allows the client to properly decrypt data that has been encrypted with legacy schemes and also lets the user choose another scheme instead of the most recent one, if need be (ex. compatibility reasons).

### Notation

* P - plaintext
* C - ciphertext
* E - cipher engine, params: key, nonce, data
* K - cipher key
* S - salt
* N - nonce
* T - Unix epoch, in seconds
* R - random byte array
* pw - encryption password
* V - encryption scheme version (allows future modifications while preserving backward compatibility)
* RNG - random number generator, params: output size in bytes
* KDF - key derivation function (scrypt), params: password, salt, output size in bytes

### Cryptographic constants
* Cipher: AES-256
* Mode of operation: GCM
* GCM tag length: 128 bits
* K length: 256 bits
* S length: 1024 bits
* N length: 96 bits
* R length: 2048 bits
* K1 KDF calls: N=2^21, r=8, p=1
* K2 KDF calls: N=2^19, r=8, p=1
    * for both cases, N is variable between 2^19 up to 2^128 with a default value of 21 for K1 and 19 for K2
        * with 2^128 one would need 288230376151711744 YiB (yobibyte) of RAM

Note: While AES-256 w/ GCM has proven to be secure for encryption up until now, we will add support for ChaCha20 w/ Poly1305 in the future as an alternative.

### Encryption

#### v00

Note: The header induces an overhead of 235 bytes per file, plus a 16-byte trailer which is due to the GCM authentication tag.

1. S1 <- RNG(64)
2. K1 <- KDF(pw, S1, K1_KDN_N, 32)
4. N1 <- (T <- current Unix epoch)
5. R <- RNG(64)
6. C <- V + S1 + N1 + K1_KDF_N + E(K1, N1, R)
7. S2 <- RNG(64)
8. K2 <- KDF(R, S2, K2_KDN_N, 32)
9. N2 <- N1 + 1
10. C <- S2 + N2 + K2_KDF_N + E(K2, N2, P)
11. Erase cryptographic parameters from memory (Kx, Sx, Nx, R, pw)

### Decryption

#### v00

1. S1 <- C[0..63]
2. N1 <- C[64..76]
3. K1_KDN_N <- C[77]
4. K1 <- KDF(pw, S1, K1_KDN_N, 32)
5. R <- E(K1, N1, C[78..157])
6. S2 <- C[158..221]
7. N2 <- C[222..234]
8. K2_KDN_N <- C[235]
7. K2 <- KDF(R, S2, K2_KDN_N, 32)
8. P <- E(K2, N2, C[236..x]
9. Erase cryptographic parameters from memory (Kx, Sx, Nx, R, pw)