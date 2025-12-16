# Prerequisites

A production dataset of ~6M keys will require ~40GB of disk space for postgres and ~15GB for the dump files.

Hockeypuck requires [PostgreSQL](https://www.postgresql.org/docs/current/index.html).
You will normally have to create a fresh database in PostgreSQL, and a user account with full privileges on that database.
The only exception is if you are using the [`docker-compose/standalone`](https://github.com/hockeypuck/hockeypuck/blob/master/contrib/docker-compose/standalone/) deployment template, which will provision a PostgreSQL instance automatically.

A public-facing instance of Hockeypuck SHOULD be located behind a [haproxy](https://www.haproxy.org/) instance with connection rate-limiting enabled. This is most easily done using the [`docker-compose/standalone`](https://github.com/hockeypuck/hockeypuck/blob/master/contrib/docker-compose/standalone/) deployment template. Otherwise, the [haproxy configuration](https://github.com/hockeypuck/hockeypuck/tree/master/contrib/docker-compose/standalone/haproxy/etc/haproxy.d) can be extracted and implemented separately.

# Migration

To migrate from SKS-keyserver to Hockeypuck:

* [Perform a dump from SKS-keyserver to local disk](https://github.com/SKS-Keyserver/sks-keyserver/wiki/DumpingKeys). The dump itself should be no more than 20GB in size. The procedure may however require up to 25GB of extra (temporary) disk space, if using the "filesystem snapshots" method.
* If using `docker-compose/standalone`, [follow the instructions there](https://github.com/hockeypuck/hockeypuck/blob/master/contrib/docker-compose/standalone/).
* Otherwise:
    * Install Hockeypuck [from source](https://github.com/hockeypuck/hockeypuck/releases) or [docker image](https://github.com/hockeypuck/hockeypuck/pkgs/container/hockeypuck).
    * [Configure it](https://hockeypuck.io/configuration.html#TOC_1.3.1.) with a PostgreSQL connection string.
    * Incant `hockeypuck-load {{dumpfile-directory}}` to load the dumps.
    * Now start up your service.

It is recommended not to enable any partner keyservers when initially setting up and testing Hockeypuck.
Most keyserver operators will wish to test the haproxy rate limiting before peering - this ensures that no one keyserver can be used as a back door for abuse into the rest of the network.
In addition, existing sync partners may see a large delta of keys when re-connecting to your new Hockeypuck instance, and this may result in unnecessary network and/or disk traffic.
Please compare notes with your peers before re-enabling sync with your partners.