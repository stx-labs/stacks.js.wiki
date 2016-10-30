# Getting Started with Blockstack CLI.

Please see the latest documentation [here](https://blockstack.org/docs).

**Terminology**

* **immutable data**:  This is content-addressed data whose hashes are written to the underlying blockchain in an OP_RETURN transaction, signed off by the writer's private key.  The rationale behind providing "immutable" data is to provide a way of a writer to upload data that will not change, but whose integrity and owner can be confirmed by the blockchain.  Immutable data can be hosted anywhere by anyone; a reader can verify that a given piece of data is authentic and owned by someone (given that someone's public key) by checking for its hash and signature in the OP_RETURN.  The reader does not have to trust the source of the data; only the blockchain.

* **mutable data**:  This is named data whose existence, ownership, and location are written to the underlying blockchain in an OP_RETURN transaction, signed off by the writer's public key.  The rationale behind providing "mutable" data is to provide a way for a writer to upload data that will change frequently, but still guarantee to the reader that the data the reader gets is authentic and fresh.  Mutable data must be hosted on one of a pre-defined set of servers, but the data's ownership, location, and any extra unchanging metadata are confirmed by the blockchain.  The API for mutable data envelopes a read and write protocol that additionally ensures that readers will only receive authentic data, and that readers cannot be fed old versions of data once they have been seen for the first time.

* **ancillary storage**:  General-purpose services like our DHT, or like IPFS, Syndicate, Tahoe-LAFS, Amazon S3, or even a simple FTP server.  They merely hold copies of the data we send them; we construct the data such that they cannot serve data that a writer did not produce, and cannot serve an older version of data to a reader once the reader has seen a newer version.

* **default ancillary storage provider**:  The Blockstack client library can be configured to contact a default storage provider, specific to the application.  Each method lets the caller choose how to contact ancillary storage of its choice, but in the context of a single application that hosts replicas of user data, this is redundant (hence the need to add a notion of a default provider).

* **zone file**:  A DNS zone file encoding, among other things, the name and locations of mutable data via `URI` resource records.  By default, the on-chain hash associated with each name is the hash of a zone file.
