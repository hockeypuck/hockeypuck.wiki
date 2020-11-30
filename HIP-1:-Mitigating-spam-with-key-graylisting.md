This comes out of thinking about #79. Hostile key material can be blocked now, but at a cost -- we could potentially exclude legitimate updates to keys that have been spammed, and that could be harmful to the WoT.

# Motivation

Once a key grows beyond a reasonable size (1MB is probably a sensible limit), its entire contents become suspect. We don't know if the entire key was maliciously created, or if parts of it are legitimate with signature spam added to an innocent user's key. The only way to overcome this is by authenticating the content in such keys.

PGP lacks _objective_ mutual authentication. Keyservers are not intended to guarantee or certify the authenticity of a key for any particular purpose -- instead, they merely relay key content. The one job a keyserver has to do, is to make sure that new signatures are available to all who might want to communicate with the key's owner, or verify the authenticity of that key's signatures.

Ultimately it is the responsibility of the OpenPGP user to know _which_ keys they want to trust in their own WoT. Anyone can create keys purporting to be anyone, and upload their keys to a keyserver. Because of this rootless nature, there is no objective means of authenticating keys in the global pool of OpenPGP keyservers. Troublemakers have exploited this property and attacked the global keyserver network in the following ways:
- Submitting keys with a large number of small attestations, which appear to have been made by automatically generated unique signing keys. Some of these are quite weak (making it computationally easier to generate them) but some use modern fast secure algorithms like EdDSA.
- Adding a large number of these small attestations to keys that appear to be legitimate OpenPGP users.
- Adding large sized signatures to generated or existing keys.

This has resulted in a partial DoS attack of the global keyserver pool. Keys with a sufficiently large amount of attestations can waste resources on a keyserver, cause it to run out of memory and crash, and generally increase the operating and maintenance costs. While this issue can be mitigated for keyserver operators by limiting the amount of content allowed per key, as was done in #85, this leaves WoT users still exposed to a DoS. An attacker only needs to add enough garbage signatures to a key for it to become rejected by an upper key size limit, and then no more attestations on that key will be accepted. This could be used to block communications with the target key, or compromise security, since revocations could be blocked as well.

# Examples of interactions

## Graylisted keys

Once a key crosses a max length threshold, it becomes graylisted, which enacts a special policy for the key -- only authenticated key material is accepted.

## Types of authentication

### Self-signatures

Self-signatures on graylisted keys are by definition authenticated, and so they are accepted. This ensures availability of changes to user IDs and subkeys, including revocations. Of course, the authenticated key material must all fit under the max key length limit, but if it is a legitimate key, this should not be an issue.

### Administrator decree

A keyserver administrator may decree that a key should be trusted and instruct the keyserver to unconditionally accept signatures made by it.

### Management by key owner

No one is really in a place to say which is a valid signature on a key and which is spam, other than the key holder themselves! So, we can allow the key holder to update their own keyring and update it. They'd edit the public key they want to upload with `gpg --edit-key` and the `delsig` command, then upload it clearsigned to the keyserver with something like:

```
$ gpg --export -a 6B787E5FB493FA4FD0095D106DEC2758ACD5A973 | gpg --clearsign | curl -X POST --data @/dev/stdin https://keys.hockeypuck.io/pks/add
```

### Trusted peers

What if a key becomes graylisted among several hockeypuck keyservers in a pool? We can designate peers as a source of authenticated key material for graylisted keys. Operators of trusted keyservers should probably already agree on max key length and other filtering limits. This designation would be opt-in, so that hockeypuck can still gossip with legacy keyservers without compromising graylist policy.

# Design
TODO

# Out of scope

## Email notification / verification

While the keyserver could be proactive and email the graylisted key holder by user ID, this has several problems:
- Operational overhead of being able to send trusted mail from the keyserver.
- Key holder may get emailed by a lot of keyservers. There'd be no coordination among them.
- Key holder may not have an active email address, like a package signing key.

## New web UIs or APIs for key management

While one can imagine all sorts of neat solutions to allow users to "edit their key preferences" via OpenPGP encrypted-emailed links or clearsigned HTTP requests, this would need some serious market validation to be worth the effort.

# Security considerations
TODO

# Compatibility

## Impacts on peering
If several keyservers are peering and have similar size limits, they will effectively share 

# Plan
TODO