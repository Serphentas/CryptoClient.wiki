Latest commit:
* Encryption/decryption of local files
* Paralleled encryption/decryption (causes a memory leak: see issue #1)
    * Each select file will be process by its own Thread, effectively processing all files at the same time

v0.1:
* Encryption/decryption of local files