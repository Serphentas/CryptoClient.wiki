To do:
* Commander view on the DefaultFrame
* Remote access to cloud service
* Proper authentication using TLS and scrypt (or another proper KDF)
* File/directory sharing via a unique access link, possibly protected by a password
    * ACLs
* UI adjustments
* Logging (for crashes, etc.)

Latest commit:
* Encryption/decryption of local files
    * Parallelized mode available (causes a memory leak: see issue #1)
        * Each select file will be process by its own Thread, effectively processing all files at the same time
* Plaintext authentication, using SHA384

v0.1:
* Encryption/decryption of local files