# *** _draft_ ***
The client is responsible for encrypting/decrypting files as they are sent/received. The encryption scheme is defined below.

**Notation**
* P - plaintext
* C - ciphertext
* E - cipher engine, params: key, nonce, data
* K - cipher key
* S - salt
* N - nonce
* R - random byte array
* pw - user password
* V - encryption scheme version (allows future modifications while preserving backward compatibility)
* RNG - random number generator, params: output size in bytes
* KDF - key derivation function (likely scrypt), params: password, salt, output size in bytes

**Cryptographic constants**
* Cipher: AES-256
* Mode of operation: GCM
* GCM tag length: 128 bits
* K length: 256 bits
* S length: 1024 bits
* N length: 96 bits
* R length: 2048 bits
* N KDF calls: CPU/RAM cost = 2^14, block size = 8, parallelization = 1
* K KDF calls: CPU/RAM cost = 2^19, block size = 8, parallelization = 1

_Note: AES w/ GCM will probably be swapped for ChaCha20/Poly1305 due to the attack vectors that affect GCM._
_Note: the header induces an overhead of 553 bytes per file.

### Encryption

1. S1 <- RNG(128)
2. K1 <- KDF(pw, S1, 32)
3. N <- KDF(RNG(256), RNG(256), 24)
4. N1 <- N[0..11]
5. R <- RNG(256)
6. C <- V + S1 + N1 + E(K1, N1, R)
7. S2 <- RNG(128)
8. K2 <- KDF(R, S2)
9. N2 <- N[12..23]
10. C <- S2 + N2 + E(K2, N2, P)
11. Erase cryptographic parameters from memory (Kx, Sx, Nx, R, pw)

### Decryption

1. V <- C[0]
1. S1 <- C[1..128]
2. N1 <- C[129..140]
3. K1 <- KDF(pw, S1, 32)
4. R <- E(K1, N1, C[141..412])
5. S2 <- C[413..540]
6. N2 <- C[541..552]
7. K2 <- KDF(R, S2, 32)
8. P <- E(K2, N2, C[553..x]
9. Erase cryptographic parameters from memory (Kx, Sx, Nx, R, pw)