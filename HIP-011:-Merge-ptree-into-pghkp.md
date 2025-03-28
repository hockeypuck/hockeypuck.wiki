See also https://github.com/hockeypuck/hockeypuck/issues/381

# Motivation

There are ongoing issues with index consistency due to the dual-database structure of the SKS protocol. While these should be mitigated at runtime, in particular using writebacks, it would be more robust to unify the databases so that updates could be guaranteed transaction safe. 

# Design



# Out of scope



# Security considerations



# Compatibility

Postgres schema migrations are a hard prerequisite (https://github.com/hockeypuck/hockeypuck/issues/252)

# Plan

