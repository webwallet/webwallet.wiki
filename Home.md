# WebWallet API

## About
WebWallet is an API specification for **managing balances on the Web**. It defines rules and data structures for  keeping accounts and clearing transactions using cryptography, and is based a UTXO model in which all state transitions are **driven by digital signatures**.

The API is inspired by the the notion of **information about debts** in the form of IOUs, the principles of logical decentralization and permissionless publishing of the World Wide Web, and the use of asymmetric cryptography for independent verification of the Bitcoin protocol.

WebWallet is focused on solving the problem of **transaction clearing on the Web**, instead of transaction settlement on the Internet, so it is intended to be used as a clearing layer on top of some settlement layer, not as a standalone transactional solution.

## Concepts
### IOUs ("I Owe You")
An IOU is a **promise to pay**, not a payment itself. WebWallet is **not for making payments**, but for keeping track of digitally signed promises to pay. These promises represent liabilities in a clearing system, instead of assets in a settlement system. 

IOUs are modeled as JSON documents with three root properties: **hash** (for integrity purposes), **data** (the instructions for moving balances) and **meta** (digital signatures and other metadata). The overall data structure for IOUs is shown below.

```json
{
  "hash": {
    "value": "cryptographic-hash"
  },
  "data": {
    "domain": "wallet.example.com",
    "source": "sender-address",
    "target": "receiver-address",
    "amount": "100",
    "symbol": "issuer-address",
    "...": "..."
  },
  "meta": {
    "signatures": [{
      "string": "digital-signature"
    }]
  }
}
```

## See also
- [Design rationale](https://webwallet.gitbooks.io/design/content/)
- [Node.js implementation](https://github.com/webwallet/api)
- [NPM packages](https://www.npmjs.com/~webwallet)


