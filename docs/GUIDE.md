# Developer Guide

This document explains how the NoobChain codebase works, detailing its main modules, functions, configuration, inputs, and outputs.

## Main Modules and Functions

### `NoobChain.java`
This is the main driver class that manages the blockchain array list, runs the execution flow, and validates the chain.

- `main(String[] args)`: Initializes the blockchain, creates and mines three blocks sequentially, checks chain validity, and outputs the JSON representation of the blockchain to the console.
- `isChainValid()`: Iterates through the blockchain starting from index 1 to verify integrity. It checks three conditions for each block:
  1. The registered `hash` matches the newly calculated hash (`currentBlock.calculateHash()`).
  2. The `previousHash` matches the actual hash of the preceding block (`previousBlock.hash`).
  3. The block's hash satisfies the proof-of-work difficulty requirement (starts with the required number of zeros).

### `Block.java`
Defines the structure of an individual block in the chain.

- `Block(String data, String previousHash)`: Constructor that sets the block data and previous hash, records the current timestamp using `new Date().getTime()`, and computes the initial block hash.
- `calculateHash()`: Computes an SHA-256 hash string by combining the `previousHash`, `timeStamp`, `nonce`, and `data` fields.
- `mineBlock(int difficulty)`: Implements the Proof of Work algorithm. It loops, incrementing the `nonce` and recalculating the hash, until the resulting hash begins with a target string composed of `difficulty` number of leading zeros.

### `StringUtil.java`
Provides cryptographic utility methods.

- `applySha256(String input)`: Takes an input string and generates its SHA-256 cryptographic hash using Java's `MessageDigest`. Returns the resulting hash as a lowercase hexadecimal string.

### `Wallet.java`
Provides a basic structure for handling cryptographic keys.

- `Wallet()`: Constructor that calls `generateKeyPair()` upon instantiation.
- `generateKeyPair()`: Generates an elliptic curve key pair (ECDSA using the "BC" provider and "prime192v1" curve, with a "SHA1PRNG" secure random instance) and assigns the generated private and public keys to the class fields.

## Configuration

- `difficulty`: Defined as a static integer in `NoobChain.java`:
  ```java
  public static int difficulty = 5;
  ```
  This variable controls the Proof of Work difficulty by dictating how many leading zeros are required in a block's hash.

## Inputs and Outputs

### Inputs
- Hardcoded string messages passed to block constructors (e.g., `"Hi im the first block"`, `"Yo im the second block"`, `"Hey im the third block"`).
- Previous block hashes passed to link blocks together.

### Outputs
- Console messages indicating mining progress and success (e.g., `"Trying to Mine block 1... "`, `"Block Mined!!! : [hash]"`).
- Chain validation status printed to the console (e.g., `"Blockchain is Valid: true"`).
- A pretty-printed JSON representation of the entire blockchain output to the console via the Google GSON library.
