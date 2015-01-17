# Hockeypuck Project Status

### 2015/01/17

Happy new year! I've come back from break with quite a bit of enthusiasm for picking up Hockeypuck development and making OpenPGP more awesome. Here's what I've got in store:

# 1.1 -> 2.0 Roadmap

I've decided to cut 1.1 at 4cd77b21821fc3b9e61868e2f71f75ce79c1a025.

## gopkg.in

I've decided to version APIs with gopkg.in. Project dependencies with unstable APIs will get forked into the hockeypuck org and versioned, to avoid future interruptions. My goal here is for hockeypuck to be go-gettable and runnable.

Hockeypuck 1.1 will be branched at v1 and import paths updated there. 1.1 is in maintenance bugfix mode and not being actively developed.

New development will go into master until v2 is stable enough to branch.

## conflux updates

Prior conflux master has been branched at v1, and is now versioned at gopkg.in/hockeypuck/conflux.v1.

I've gotten a few feature requests around SKS recon that have required improvements to the [conflux](https://github.com/cmars/conflux) project that provides the set reconciliation algorithm & protocol. A brief summary of what's been done:

* [BurntSushi TOML](https://github.com/BurntSushi/toml) for marshaling recon settings into a model struct.
* Support partners listening on different addresses for HKP and recon. Support for IPv6 addresses.
* [logrus](https://github.com/Sirupsen/logrus) for log levels and structured log messages. Hoping to turn down the noise in logs...
* [errgo](https://gopkg.in/errgo.v1) for improved error management and traceability in logs.
* [tomb](https://gopkg.in/tomb.v2) for concurrency management. tomb provides a simple goroutine lifecycle management pattern that isn't hard to implement, but it is very nice to tuck that concern away and not have to deal with "shutdown" channels all over the place.
* Improve the coding style. I started conflux (and hockeypuck) without much Go experience, and it's starting to show...
* Migrated tests to use [gocheck](https://gopkg.in/check.v1) suites. Tests are much simpler and seem to be more repeatable & reliable now.

The above is API versioned at [gopkg.in/hockeypuck/conflux.v2](https://gopkg.in/hockeypuck/conflux.v2). I'll be adding more godocs to v2 and fixing bugs but that's about it.

An upcoming v3 might have some additional improvements to the prefix tree interface & backends. I'd like them to better support transactional inserts & removes.

## Database backend refactoring

I've recently gotten a contribution towards decoupling the key storage from PostgreSQL. I'm very excited about this, as not only will it enable new applications for working with the WoT, it will make the handlers much more testable. And this fits well with plans I have below..

## conflux.v2-style improvements

Most of the above improvements I've recently introduced into conflux, I'd like in hockeypuck.v2 as well.

## Simplified approach to workers

I'd like to replace the Hockeypuck worker pool with a rate-limiting http.Handler -- effectively pushing this concern down to middleware and out of the HKP handlers.

## Improved data modeling

I'd like to separate the data models for:

* Processing OpenPGP packets
* Binding to database queries
* Sending HKP responses

This will make it much easier to test things independently (such as the SKS-compatible packet hashing), it'll also help support new backends and feature requests I've gotten for custom HKP response templates.

I'd also really like to start supporting a Content-Type: application/json response for all requests.

## Improved OpenPGP support

I recently started using GnuPG 2.1.0, and while it seems that my ECC keys are stored in Hockeypuck, they're not displayed very well. Really would like to change that, and better support users with ed25519 keys.