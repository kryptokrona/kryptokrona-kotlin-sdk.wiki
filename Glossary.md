Here is a collected glossary with some common terminology that you may encounter in this project that is valuable to read more upon to understand the code base. 

### Private/Public key

Private and public keys are a pair of codes used in cryptography for secure communication. The private key is kept secret and is used to decrypt messages that have been encrypted with the corresponding public key. The public key is shared with others and is used to encrypt messages that can only be decrypted with the corresponding private key.

This system ensures that only the intended recipient can read the message, as only they have access to the private key needed to decrypt it. Public and private keys are used in many different types of secure communication, including email encryption and digital signatures, and are a fundamental part of modern cryptography.


### Key Image

A key image is a unique, one-time-use digital representation of a cryptographic key that is used in certain types of cryptocurrencies, such as Kryptokrona.

The primary purpose of a key image is to prevent double-spending in the cryptocurrency network. When a user wants to spend their Kryptokrona coins, they must provide a key image that corresponds to the private key used to generate the transaction. The network checks the key image against a database of previously used key images to ensure that the coins being spent haven't already been used in a previous transaction. This prevents malicious users from spending the same coins more than once.

In addition to preventing double-spending, key images also enhance privacy and anonymity in the Kryptokrona network. By using one-time-use key images, it is difficult for third parties to link transactions to specific users, since each transaction has a unique key image that can't be reused. Overall, key images play an important role in the security and privacy of Kryptokrona transactions.