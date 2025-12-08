We propose an SKS-specific Trust Packet format to store and sync data that cannot be otherwise represented as part of a certificate/TPK. Such metadata would be synced between SKS peers but stripped when served to clients over HKP.

# Motivation

Keyservers may wish to store and sync config and metadata such as blocklist entries, out of band proofs, index keywords, etc. While this could be done using an additional side-band protocol, it would be elegant and efficient if metadata could be transferred using the existing sks sync process.

# Examples of interactions

TBC

# Design

Original PGP used a trust packet body consisting of two uint8 fields. GnuPG extended this by a minimum of four extra bytes, three bytes containing “gpg” in UTF-8, and one uint8 field denoting the context (key, userid, or signature), followed optionally by further GnuPG-specific fields.

The body of an SKS trust packet is as follows:

* Two zero bytes
* Three domsep bytes containing either “sks” or “SKS” in UTF-8
* One byte to denote context (same code points as GnuPG)
* An unhashed signature subpacket area consisting of the rest of the packet body

Metadata is generally stored as notation subackets in the user namespace, but other subpacket types may also be included if appropriate.

The SKS trust packet comes in two forms:

* A “quiet trust packet” has a lowercase domsep string of “sks”, and is omitted from SKS digest calculations. It is therefore only synced as a side effect of another update, and is used for non-critical metadata. It can be safely served to legacy peers, as they will silently discard it.

* A “noisy trust packet” has an uppercase domsep string of “SKS”, and is included in SKS digest calculations. If it is not present on both sides, it will therefore cause sync failure, so is used only for critical information, or where sync failure is unavoidable (e.g. with mismatched blocklists)

(To be continued…)

# Out of scope

TBC

# Security considerations

TBC

# Compatibility

Quiet trust packets should not cause compatibility issues with peers that correctly ignore foreign trust packets, since they will be discarded on import and older SKS servers should therefore not include them in the SKS hash. Noisy trust packets will require a filter bump to ensure they are hashed correctly on both sides.

Neither form of trust packet is intended to be exported to clients, however clients should ignore foreign trust packets and should therefore be unaffected if a keyserver were to accidentally serve them. 

# Plan

TBC