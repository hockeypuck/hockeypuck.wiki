# Motivation

The current SKS protocol (v1.1.6) has many issues, including:

* It does not deal well with eventual inconsistency, e.g. when peers have different filter policies
* It cannot tell which peer has newer changes, so often makes a wasteful wrong-way sync
* It is prone to DoS attacks such as spam third-party signatures
* Non-semantic changes such as reordering and invalid packets can cause sync failure

Modifications to the SKS protocol have been [discussed previously](https://lists.gnu.org/archive/html/sks-devel/2018-05/msg00055.html); this HIP is an attempt to lay out a concrete design based on an [earlier comment](https://github.com/hockeypuck/hockeypuck/issues/137#issuecomment-1004259778) on #137.

SKS v1.1.6 uses an MD5 hash of the entire public key bundle as the object identifier. This is efficient at detecting changes, but is overly sensitive. In particular, it detects non-semantic differences such as packet reordering and malformed packets, which can cause key update churn if peers do not treat such non-semantic information identically. It also cannot detect which end of a peering connection has new information, only that the objects differ - this makes the object recovery process inefficient because up to half of all recovery requests may be in the wrong direction and elicit no new information.

# Design

The proposed SKS v2 protocol creates a semantically-aware object identifier by annotating a digest with unhashed metadata. This will eliminate many of the issues that arise from treating public keys as opaque blobs. v2 annotated hashes will not be generated from TPKs, but from individual self-signature packets. This is conceptually similar to the [differential public key](https://github.com/hockeypuck/hockeypuck/issues/137#issuecomment-1004259778) proposed previously, except that a TPK does not need to be deconstructed into separate DPKs at any point - annotated hashes are just identifiers, and a query for any of the v2 hashes associated with a given key should return the full TPK.

The v2 annotated hash will be 256 bits long, consisting of the following fields: (TBC)

* signature context (4 bits)
* signature version (4 bits)
* signature type (8 bits)
* the most significant eight octets of the primary key's fingerprint (64 bits)
* the most significant two octets of the signed digest (16 bits)
* the SHA1 hash of the signature packet, with a zero length unhashed area (160 bits)

In most cases, the signature version and type uniquely identify the version and tag of the packets that were signed over. The signature context is used to resolve the remaining ambiguous cases:

* 0x00 - all contexts not specified below
* 0x01 - signature is a certification or revocation made over a User Attribute (signature types 0x10-0x13 and 0x30)
* 0x02 - signature is a direct revocation (signature type 0x30)
* 0x03 - signature is a v3 sig made by a v4 key (signature type 0x18)

All other context values are reserved. Third party signatures are not recorded in the ptree.

V2 recon then uses the 257-bit finite field already defined in the Conflux code. The inclusion of signature metadata allows clients to limit the number of recovery requests they make, via deduplication or filtering (e.g. dropping support for v3 keys).

## Performance considerations

A peer may improve performance by neglecting recon and/or recovery requests for signature types and versions that it does not support. This can be done by skipping branches of the ptree that are known to contain nothing of interest. The information most relevant to such a decision is therefore placed in the most significant bits of the annotated hash.

# Out of scope

This proposal is orthogonal to first-party attested third-party certifications (1pa3pc) as described in rfc4880bis and implemented in some client software. 1pa3pc packets would be treated as self-sigs under the above scheme, and are therefore compatible, however some of the advantages of 1pa3pc can be obtained with v2 recon alone, as third-party sigs will not readily propagate.

Updates to the merge strategy and treatment of revocations are treated in [HIP 3](https://github.com/hockeypuck/hockeypuck/wiki/HIP-3:-Timestamp-aware-merge-strategy) and [HIP 4](https://github.com/hockeypuck/hockeypuck/wiki/HIP-4:-Third-party-revocation-sig-distribution) respectively, however it is recommended that all three be taken together for maximum effect.

# Security considerations

Although SHA1 digests are not considered cryptographically secure, their use in recon is not a concern. If we require that all keyserver implementations that support SKS v2 also validate self-sigs, they should not expose a cryptographically invalid signature packet to their peers. This significantly constrains the preimage space available to an attacker, and a hash collision will only impact recon performance of the colliding keys, not their integrity.

Note that restricting the distribution of third-party sigs may also restrict the distribution of revocations of those sigs, which is undesirable. See HIP 4 for a solution.

# Compatibility

Recon-as-client can detect the protocol version number of the server at connection time and support SKS v1.1.6 or v2 as appropriate for the peer server. Since bidirectional peering is the established norm, this will allow for backwards compatibility with peers that only support SKS v1.1.6, even if those peers will refuse to connect to a server that advertises v2.

Only changes that involve a new self-signature will be visible to v2 recon, however this encompasses the vast majority of meaningful use cases (expiry, revocation, updates to IDs and subkeys). The only significant use case that does not require a new self-sig is the attachment of a third-party sig - however this lack of support can be considered a feature as it will slow down the propagation of key poisoning attacks. Note that third-party sigs will still propagate, but only after a new self-sig is attached.

See HIP 3 and HIP 4 for further proposals to better handle third-party signatures.
See also [#246](https://github.com/hockeypuck/hockeypuck/issues/246).

Unlike other OpenPGP registries, there is no private use area defined for signature types - we have instead abused the existing assigned code points (0x10-0x13). This should not cause compatibility issues with other software because these code points only carry their modified meanings within the context of v2 recon, and the original signature type values can be extracted from the recovered signature packets.

The maximum signature version supported is 15.