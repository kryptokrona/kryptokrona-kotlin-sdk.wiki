Here is a collected glossary with some common terminology that you may encounter in this project that is valuable to read more upon to understand the code base and the project.

## Cryptography

### Public/Private Key

Private and public keys are a pair of codes used in cryptography for secure communication. The private key is kept secret and is used to decrypt messages that have been encrypted with the corresponding public key. The public key is shared with others and is used to encrypt messages that can only be decrypted with the corresponding private key.

This system ensures that only the intended recipient can read the message, as only they have access to the private key needed to decrypt it. Public and private keys are used in many different types of secure communication, including email encryption and digital signatures, and are a fundamental part of modern cryptography.


### Public/Private View Key

Public/private view key pair is used to enable a user to see their transaction history without revealing their balance to others. The public view key is shared with others, and it allows them to view the transactions that have been sent to that user's address. The private view key is kept secret by the user and allows them to decrypt the transaction data and view their full transaction history. Essentially, the public view key enables others to verify that the user has received payments without revealing the user's balance, while the private view key enables the user to see their own balance.


### Public/Private Spend Key

Public/private spend key pair is used to enable a user to spend their funds without revealing their identity. The public spend key is used to receive payments from other users, and it allows others to verify that the user has indeed sent funds to their address. The private spend key, on the other hand, is kept secret by the user and allows them to sign transactions and spend their funds. Essentially, the public spend key allows others to verify that the user has sent funds without revealing the user's identity, while the private spend key enables the user to spend their funds without revealing their identity.

### Key Image

A key image is a unique, one-time-use digital representation of a cryptographic key that is used in certain types of cryptocurrencies, such as Kryptokrona.

The primary purpose of a key image is to prevent double-spending in the cryptocurrency network. When a user wants to spend their Kryptokrona coins, they must provide a key image that corresponds to the private key used to generate the transaction. The network checks the key image against a database of previously used key images to ensure that the coins being spent haven't already been used in a previous transaction. This prevents malicious users from spending the same coins more than once.

In addition to preventing double-spending, key images also enhance privacy and anonymity in the Kryptokrona network. By using one-time-use key images, it is difficult for third parties to link transactions to specific users, since each transaction has a unique key image that can't be reused. Overall, key images play an important role in the security and privacy of Kryptokrona transactions.

### Symmetric/Assymetric Cryptography

Symmetric cryptography, also known as secret-key cryptography, is a method of encrypting and decrypting data using a single shared secret key. In this method, both the sender and receiver of a message share the same key, and the sender uses the key to encrypt the message, while the receiver uses the same key to decrypt it. The key must be kept secret to maintain security, and any compromise of the key could compromise the security of the encrypted data. Symmetric cryptography is fast and efficient, but it suffers from the problem of key distribution - the difficulty of securely sharing the key with the intended recipient.

Asymmetric cryptography, also known as public-key cryptography, is a method of encrypting and decrypting data using two separate keys - a public key and a private key. In this method, the sender encrypts the message using the receiver's public key, which can be freely shared, and the receiver uses their private key to decrypt it. Conversely, the sender can digitally sign a message using their private key, which can be verified using their public key. Asymmetric cryptography provides a solution to the problem of key distribution, as the public keys can be shared openly without compromising security. Asymmetric cryptography is slower and more resource-intensive than symmetric cryptography, but it provides better security and key management capabilities.

### Nonce

A nonce is a random or pseudo-random number that is used only once in cryptographic protocols. The purpose of a nonce is to add randomness and uniqueness to a message, preventing replay attacks and ensuring that the same message cannot be used twice. Nonces are often used in combination with other cryptographic primitives such as encryption, digital signatures, and message authentication codes.

### Hash

A hash function is a mathematical function that takes in an input (or message) of arbitrary size and produces a fixed-size output, called a hash or message digest. The output of a hash function is unique to the input, meaning that any small change in the input results in a vastly different output. Hash functions are used in cryptography for a variety of purposes, including password storage, message integrity verification, and digital signatures.

### Key Derivation

Key derivation is the process of generating one or more secret keys from a shared secret, such as a password or a Diffie-Hellman shared secret. The process typically involves a key derivation function (KDF), which takes in the shared secret and produces one or more keys. The purpose of key derivation is to generate a unique key for each use case, ensuring that if one key is compromised, other keys are not affected. Key derivation is often used in conjunction with password-based authentication, where a password is used to derive a secret key for use in symmetric cryptography.


## Blockchain

### Proof of Work (PoW)

### Difficulty

### CryptoNight Algorithm

CryptoNight is a hashing algorithm used in several cryptocurrencies, including Kryptokrona. It was designed to be ASIC-resistant, meaning that it is difficult to create specialized hardware that can perform the calculations required to mine coins using this algorithm.

### Hashrate

### Outputs

### Transaction

### Local/Remote Nodes

### Genesis Block

### Subaddress

### Stealth Address

### Ring Signatures



### Mnemonic Seed

### Block Height

Block height is the number of blocks added to a blockchain since its inception, which serves as a measure of how far the blockchain has progressed and helps to ensure the integrity and security of the blockchain.

### Node

In a decentralized cryptocurrency or blockchain network, a node is a computer or server that independently verifies and validates transactions, contributes to the creation of new blocks, and helps maintain the integrity and accuracy of the blockchain ledger.

### Pool

In cryptocurrency mining, a pool is a group of individual miners who work together to increase their chances of earning rewards. Each miner contributes their computing power to the pool, which then collectively works to solve the complex mathematical problems required to mine new blocks and earn rewards.

### Peer


## Misc

### Remote Procedure Call (RPC)

Remote Procedure Call (RPC) is a technology that allows a computer program to execute a subroutine or procedure on a remote server, as if it were running locally. In an RPC, a client sends a request message to a remote server, which then processes the request and returns a response message. The client program does not need to know how the server processes the request; it only needs to know the parameters of the request and the expected format of the response.