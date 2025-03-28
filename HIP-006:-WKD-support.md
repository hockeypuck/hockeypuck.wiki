(Note that this may no longer be required if we are migrating to HKP-based key discovery, as per the latest HKP draft)

If Hockeypuck exposed a WKD endpoint, domain owners could use hockeypuck instead of other WKD implementations that lack sufficient features.

# Motivation

Other solutions for managing WKD lack features:

* hagrid does not serve third-party signatures
* gnupg-wks-server does not make it easy for admins to publish keys on behalf of users, and is not well supported by clients
* openpgpkey-control does not allow users to publish their own keys

# Examples of interactions

* A key owner would publish their key via HKPS as normal
* A client would request a key via WKD, and hockeypuck would serve the key material from its own database (if sufficient conditions were met, see below)

# Design

A domain owner could configure WKD support for her domain, in which case hockeypuck would:

1. accept WKD requests on the `/.well-known/openpgpkey/$DOMAIN/hu/` endpoint
1. discard the file part and process the query string `?l=$LOCALPART`
1. perform a userID lookup for `$LOCALPART@$DOMAIN`
1. strip all userIDs apart from the one in the query
1. restrict the results to those matching one or more validation filters
1. restrict the results to those matching one or more protocol filters
1. sort the results
1. serve the results in binary format

Initially, there would be only one validation filter:

* the userID has a valid third-party signature made by a trusted key (must be given as a fingerprint, and defaults to the server contact)

This could be extended in the future to include other validation methods such as email challenge/response.

Initially, there would be two protocol filters:

* the key is revoked
* the key is the most recently-created currently-valid one in the list of results

These could be relaxed if a future version of WKD allowed for more than one non-revoked key to be returned.

Results should be sorted so that the non-revoked key appears first.

# Out of scope

* We don't want to support WKD lookups for arbitrary domains, like KOO; only support for admin-controlled domains will be implemented.

# Security considerations

WKD is generally given a higher trust value than HKPS, since it is assumed that the WKD domain admin has control over which keys are published.
We must therefore ensure that nothing is served via WKD without a suitable validation, e.g.:

* UserID certification signature by a trusted party
* submission or update via access-controlled admin interface
* email challenge/response

# Compatibility

* No changes to existing behaviour are required.
* The WKD endpoint should conform to [the current WKD draft](https://datatracker.ietf.org/doc/draft-koch-openpgp-webkey-service/).