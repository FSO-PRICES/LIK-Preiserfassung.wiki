We recommend not to attach the PriceAdmin DB directly to the public network. A reverse proxy should be used, which also takes care of the SSL encryption / certificates.

A proxy should already exist in most environments. The proxy manages the SSL and also the forwarding from an external IP.

If there is no proxy yet, here are two instructions for setting up a proxy:

- Windows: https://blogs.msdn.microsoft.com/friis/2016/08/25/setup-iis-with-url-rewrite-as-a-reverse-proxy-for-real-world-apps/
- Linux: https://cwiki.apache.org/confluence/display/COUCHDB/Nginx+as+a+proxy

Note: For the basic installation of the CouchDB 1.6 on Linux or OS server, see also the detailed [installation guide](https://github.com/FSO-PRICES/img/blob/master/CouchDB_1.6_InstallationGuide.pdf).