# Apache ZooKeeper for TOS privacy policy

ZooKeeper stores znode values, paths, ACLs, and coordination metadata written by applications. It processes client session and authentication requests and stores snapshots and transaction logs on your NAS. The NAS administrator controls access to those files and may also retain Docker service logs with client addresses and runtime events.

The supplied standalone service has no configured telemetry or cloud storage. Docker Engine retrieves the upstream ZooKeeper image from Docker Hub when needed, which exposes standard registry-request and network metadata to Docker Hub. The package maintainer does not receive znode data, credentials, or logs. Clients you authorize may read or update data within their configured ACLs.

The service runs as an unprivileged account, requires mutual TLS and keeps its keys in a restricted configuration directory. Protect that directory, client identity files, backups and Docker Manager access.

The NAS administrator sets retention of ZooKeeper state, logs, and backups. Use authorized ZooKeeper clients to read, correct, or delete znodes. Remove preserved snapshots, transaction logs, and backups when deleting the full local instance. Contact your NAS administrator about stored data. Use this repository's issue tracker for packaging support without attaching credentials or znode data.
