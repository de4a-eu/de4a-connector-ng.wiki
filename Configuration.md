The configuration handling is based on ph-config. See https://github.com/phax/ph-commons/wiki/ph-config for details.

## General

This section covers configuration items that affects all areas except the AS4 gateways.

* **`global.debug`** (boolean) - enable development debug functionality
* **`global.production`** (boolean) - enable production mode (performance optimizations, less checks)
* **`global.instancename`** (string) - this is only used as the log prefix if the tracker is used

* **`http.proxy.enabled`** (boolean) - is an HTTP proxy needed? Defaults to `false`.
* **`http.proxy.address`** (string) - the URL of the proxy server (including the scheme) (e.g. `http://proxy.local`)
* **`http.proxy.port`** (int) - the port to access the HTTP proxy server (e.g. `8080`)
* **`http.proxy.username`** (string) (since 0.2.13) - the optional proxy user name
* **`http.proxy.password`** (string) (since 0.2.13) - the optional proxy password
* **`http.proxy.non-proxy`** (string) - a list of hosts that should not be proxied. Use the pipe character as the separator for multiple entries (as in `localhost|127.0.0.1`).
* **`http.tls.trustall`** (boolean) - use this to disable the hostname and trusted certificate check for SSL/TLS connections. Defaults to `false`.
* **`http.connection-timeout`** (int) - the HTTP connection timeout in milliseconds
* **`http.read-timeout`** (int) - the HTTP read/socket timeout in milliseconds

* **`de4a.tracker.enabled`** (boolean) - enable or disable the remote tracker. Defaults to `false`.
* **`de4a.tracker.viahttp`** (boolean) - `true` if the tracker should use http for transmission, `false` if it should use TCP. The default is TCP (aka `false`). When using an HTTP proxy, this should be set to `true`, as most HTTP proxies don't let plain TCP traffic through.
* **`de4a.tracker.url`** (string) (deprecated since 0.2.3) - the URL where the tracker is collecting data elements
* **`de4a.tracker.url.tcp`** (string) (since 0.2.3) - the TCP URL where the tracker is collecting data elements
* **`de4a.tracker.url.http`** (string) (since 0.2.3) - the HTTP/HTTPS URL where the tracker is collecting data elements
* **`de4a.tracker.topic`** (string) - the tracker topic (left pane)

* **`de4a.ial.url`** (string) (since 0.2.4) - the HTTP/HTTPS URL where the IAL is waiting for queries

* **`de4a.me.implementation`** (string) - the AS4 Gateway to use. Must be set. Currently supported values are:
    * **`phase4`** for using [phase4](https://github.com/phax/phase4) - requires the subproject `dcng-phase4` on the class path
    * **`holodeck`** for using [Holodeck](http://holodeck-b2b.org/) - requires the subproject `dcng-holodeck` on the class path
* **`de4a.me.incoming.url`** (string) - the external URL to which incoming, validated documents, received via AS4, should be forwarded to.

* **`de4a.webapp.status.enabled`** (boolean) - `true` if the `/status` API is enabled and may return details, `false` if not. Defaults to `true`.
* **`de4a.webapp.data.path`** (string) - The storage path for file etc. inside the Connector.

* **`de4a.smp.http.useglobalsettings`** (boolean) - `true` to use the global configuration items or `false` to use the custom ones from "smp client configuration". Defaults to `true`.
* **`de4a.smp.usedns`** (boolean) - use the SML system to dynamically discover partner systems? This should only be `false` for testing purposes. In production this should always be `true`.
* **`de4a.smp.tls.trustall`** (boolean) (since 0.2.5) - use this to disable the hostname and trusted certificate check for SMP client SSL/TLS connections. This overwrites the global `http.tls.trustall`. Defaults to `false`.
* **`de4a.smp.static.endpointurl`** (string) - the absolute URL of the AS4 endpoint URL. This is only evaluated if `de4a.smp.usedns` is `false`. **Caution:** if this is used, dynamic discovery is disabled and all messages are send to the same AS4 gateway
* **`de4a.smp.static.certificate`** (string) - the PEM encoded X509 certificate of the AS4 gateway. This is only evaluated if `de4a.smp.usedns` is `false`. **Caution:** if this is used, dynamic discovery is disabled and all messages are send to the same AS4 gateway
* **`de4a.smp.static.smpurl`** (string) - the absolute URL of the SMP to use. This is only evaluated if `de4a.smp.usedns` is `false`. **Caution:** if this is used, dynamic discovery is partially disabled and all participants are queried from the same SMP
* **`de4a.smp.sml.id`** (string) - the ID of a predefined SML configuration to be used. This can effectively be `digitprod` (CEF SML) or `digittest` (CEF SMK). The recommended value for this property is `digittest`. This is the preferred way to specify the SML. This is only evaluated if `de4a.smp.usedns` is `true`.
* **`de4a.smp.sml.name`** (string) - internal name of the SML. Defaults to `DE4A SML`. This is only evaluated if `de4a.smp.usedns` is `true` and if `de4a.smp.sml.id` is not valid. **Caution:** don't use it, except you know what you are doing
* **`de4a.smp.sml.dnszone`** (string) - the DNS zone of the SML. This is only evaluated if `de4a.smp.usedns` is `true` and if `de4a.smp.sml.id` is not valid. **Caution:** don't use it, except you know what you are doing
* **`de4a.smp.sml.serviceurl`** (string) - the management service URL of the SML. This is only evaluated if `de4a.smp.usedns` is `true` and if `de4a.smp.sml.id` is not valid. **Caution:** don't use it, except you know what you are doing
* **`de4a.smp.sml.clientcert`** (boolean) - is a client certificate need when talking to this SML. This is only evaluated if `de4a.smp.usedns` is `true` and if `de4a.smp.sml.id` is not valid. **Caution:** don't use it, except you know what you are doing

Additionally the configuration items of the SMP client should be configured. The complete description can be found at https://github.com/phax/peppol-commons#configuration - the main items are:
* **`smpclient.truststore.type`** (string): the type of key store to be used (either `JKS`, `PKCS12` or `BCFKS` - case insensitive). Defaults to `JKS`.
* **`smpclient.truststore.path`** (string): the location of the trust store (of the specified type) to be used.
* **`smpclient.truststore.password`** (string): the password to access the trust store.


## phase4 specific

This section contains the configuration items specific to the usage of the phase4 AS$ Gateway.
They are evaluated only by the `dcng-phase4` subproject.
The HTTP connection parameters are taken from the general configuration (the `http.*` items - see above).

* **`phase4.datapath`** (string) - The base path where phase4 should store data to. This property is only used if `de4a.webapp.data.path` is not used (which only has effect in `dcng-webapp-*`).
* **`phase4.debug.http`** (boolean) - `true` if AS4 HTTP debugging should be enabled. Recommended to be `false`. Switch the debug level of the used SLF4J Logger to "debug" for a more verbose output. This configuration item is only evaluated once on startup.
* **`phase4.debug.incoming`** (boolean) - `true` to debug log certain details of incoming AS4 messages. This configuration item is evaluated for each incoming message.
* **`phase4.dump.incoming.path`** (string) - The absolute path on disk where incoming messages should be dumped to. If the value of this property is `null` or an empty String no dumping happens. This configuration item only evaluated once on startup.
* **`phase4.dump.outgoing.path`** (string) - The absolute path on disk where outgoing messages should be dumped to. If the value of this property is `null` or an empty String no dumping happens. This configuration item only evaluated once on startup.
* **`phase4.send.fromparty.id`** (string) - The `From/PartyId` value for receiving party id. This value must be set and should be the CN part of the sender's X.509 AS4 certificate.
* **`phase4.send.fromparty.id.type`** (string) - The `From/PartyId/@type` for sending party id. Defaults to `ignore-me` because it must be set but we don't care.
* **`phase4.send.toparty.id.type`** (string) - The `To/PartyId/@type` for receiving party id. Defaults to `ignore-me`because it must be set but we don't care.
* **`phase4.keystore.type`** (string) - the type of the keystore (either `JKS`, `PKCS12` or `BCFKS` - case insensitive) - defaults to `JKS`.
* **`phase4.keystore.path`** (string) - the path to the keystore (can be classpath relative or an absolute file)
* **`phase4.keystore.password`** (string) - the password to access the keystore 
* **`phase4.keystore.key-alias`** (string) - the alias of the key in the keystore (may be case sensitive)
* **`phase4.keystore.key-password`** (string) - the password to access the key in the keystore
* **`phase4.truststore.type`** (string) - the type of the truststore (either `JKS`, `PKCS12` or `BCFKS` - case insensitive) - defaults to `JKS`.
* **`phase4.truststore.path`** (string) - the path to the truststore (can be classpath relative or an absolute file)
* **`phase4.truststore.password`** (string) - the password to access the truststore 

## Holodeck specific

TODO
