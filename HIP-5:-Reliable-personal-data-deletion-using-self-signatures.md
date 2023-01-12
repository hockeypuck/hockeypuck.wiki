# Motivation

It is still not possible to reliably delete key material from the keyservers without manual intervention by each keyserver operator (See [#136](https://github.com/hockeypuck/hockeypuck/issues/136)). This is particularly problematic for User ID and User Attribute packets, which usually contain personal information that is regulated by e.g. GDPR, CCPA.

It is generally accepted that a key owner should be able to control the form of their key that is returned from keyservers. This proposal attempts to address the issue entirely through internal changes to keyserver operation.

# Examples of interactions

A key owner can revoke their entire key by making a direct key revocation signature. If the reason for revocation is given as "User ID no longer valid", then uploading that revocation to a synchronising keyserver will cause that keyserver to delete all personal information from its copy of the key. This revocation will automatically propagate across all synchronising keyservers, and any keyserver that implements HIP 5 will know that it should delete the same personal information. This provides a robust, distributable implementation of RTBF (right to be forgotten).

# Design

If a direct revocation signature gives "User ID no longer valid" (0x20) as its reason for revocation, then _all_ User IDs, User Attributes, and signatures over them (both first and third party) MUST be deleted from disk (subkeys and sbinds SHOULD be retained so that searches for subkey fingerprints will return the direct revocation).

"User ID no longer valid" is already defined in the standard, and has a standard interpretation when used in a UID/UAT revocation sig. Its use in a direct revocation signature is not common, but its extension to mean "_All_ User IDs no longer valid" in that context is natural. Since a key with no valid User IDs is not usable, and revocation is permanent, it is _not obviously wrong_ for a keyserver to infer that all User IDs should be deleted.

If by contrast a user wanted to declare all her User IDs to be no longer valid, but NOT imply that they should be deleted, she can revoke them individually. If she were to change her mind in the future, she could still publish a direct revocation as above.

# Out of scope

This design cannot be used to delete a specific ID from a key, because the full (plaintext) contents of an ID packet are required to validate any sig over it. Once the ID packet was deleted, the sig would no longer validate and must be discarded as it would be indistinguishable from spam. This would then fail to prevent that ID from being resubmitted in the future.

A robust selective deletion would require an opaque reference to the User ID (say, a hash of the packet contents) to be added to a direct signature, which would most likely need a new subpacket type.

It may be possible for multiple reasons for revocation to be valid, e.g. both RTBF and key compromise. Handling this scenario is not well-defined, as a compromised key may be abused to create a (possibly backdated) RTBF signature. The only robust solution from a keyserver POV would be to serve all revocations and let the client handle any ambiguity.

# Security considerations

If the user were to lose her private key material, she would no longer be able to generate a revocation signature (either deleting or non-deleting). To guard against this, it should be recommended that users generate an RTBF-revocation signature at key generation time.

To better guard against unintended deletion, we could use a novel "Reason for revocation" value instead of "User ID no longer valid", however this would require specific client support, and an update to the standard.

# Compatibility

This will result in failure to recon completely with keyservers that do not support HIP 5. It will therefore break compatibility with sks-keyserver and older versions of Hockeypuck. However, it should be noted that there is in principle no solution to RTBF that does not involve a breaking change of similar impact.

This proposal may require client support for UID-less TPKs.