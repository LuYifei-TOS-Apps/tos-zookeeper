# Apache ZooKeeper for TOS 7

This package runs Apache ZooKeeper 3.9.7 in standalone mode. It is available on x86_64 and aarch64. Clients use mutual TLS to connect on port 19215.

1. Install and start the app in App Center.
2. Copy `client.p12`, `client.password` and `servers.p12` from `config/tls/` in the app-data directory to a private directory on the client. They contain the generated client identity, its password and the trusted server certificate.
3. Point `tos-zookeeper.test` at the NAS IP on your local DNS or hosts file. The generated server certificate identifies that hostname.
4. In a ZooKeeper 3.9 client, configure the Netty socket and the copied stores. For the bundled CLI, use `JVMFLAGS` with absolute paths to your files.

```sh
export JVMFLAGS='-Dzookeeper.client.secure=true -Dzookeeper.clientCnxnSocket=org.apache.zookeeper.ClientCnxnSocketNetty -Dzookeeper.ssl.keyStore.location=/path/to/client.p12 -Dzookeeper.ssl.keyStore.passwordPath=/path/to/client.password -Dzookeeper.ssl.trustStore.location=/path/to/servers.p12 -Dzookeeper.ssl.trustStore.passwordPath=/path/to/client.password'
zkCli.sh -server tos-zookeeper.test:19215
```

Use ZooKeeper ACLs for applications sharing an instance. The bootstrap certificates expire three years after generation. Renew them before expiration by replacing the stores and their corresponding trust material. [ZooKeeper TLS configuration](https://zookeeper.apache.org/doc/r3.9.7/zookeeperAdmin.html)

The app-data directory stores snapshots in `data/`, transaction logs in `datalog/`, and settings and certificates in `config/`. Follow ZooKeeper’s backup guidance or stop the app before copying all three directories.

[Privacy policy](PRIVACY.md) · [ZooKeeper administration guide](https://zookeeper.apache.org/doc/r3.9.7/zookeeperAdmin.html) · [Upstream source and license](https://github.com/apache/zookeeper/tree/release-3.9.7)
