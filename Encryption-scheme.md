**draft**

The client is responsible for encrypting/decrypting files as they are sent/received. The following setup is used:

* Cipher: AES-256
* Key material: random
* Mode of operation: GCM
* Nonce: 128 bits, random
* GCM tag length: 128 bits

Encryption:
* Random 128b nonce & 256b key are generated, using Java's SecureRandom RNG
* These two values are stored in a password-protected database, which will be used during decryption
* The cipher is initialized with the previously generated parameters
* The input file is processed either in stream or "whole" mode (see below for more information)

Decryption:
* The nonce and the key are retrieved from the database, using the user's password
* The cipher is initialized with these parameters
* The input file is processed either in stream or "whole" mode (see below for more information)

Stream and "whole" mode:

If a given file is smaller or equal to 1MiB, it is loaded in whole for a faster processing. Else, it is streamed in chunks of 1KiB to avoid wasting memory.