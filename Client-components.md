In this section the files that are involved in the client application are briefly explained.


***


### Client.py
Main file of client application, responsible of handling user input, pooling and of delegating responsibilities to other modules.

### Utilities.py
Support module for Client.py, responsible of making API requests, showing menu text, processing user inputs, print messages information and make appropiate calls to the modules that implement the cryptography part of the project.

### Encrypt.py
Module responsible of encryption, key load, storage and generation and digital signature.

### Decrypt.py
Module responsible of integrity check and decryption.

### ECDH.py
Module responsible of creating or retrieving elliptic curve keypairs needed for Diffie-Hellman key exchange