Short instructions for the configuration of CouchDb (v.1.6.1) after installation (Note: For the basic installation of the CouchDB 1.6 on Linux or OS server, see also the detailed [installation and configuration guide for CouchDB 1.6.1](https://github.com/FSO-PRICES/img/blob/master/CouchDB_1.6_InstallationGuide.pdf) and [(**N E W**) configuration guide for CouchDB 2.3.1.] (https://github.com/FSO-PRICES/img/blob/master/CouchDB_2.3.1_ConfigurationGuide.pdf))

In this manual, the destination address is "localhost". If you have to address the CouchDB instance with an IP, then replace localhost with the IP:

1.	First, deactivate the so-called "admin-party" by adding an administrator account as follows:

a.	Address the Futon GUI of couchDB (http://localhost:5984/_utils/) and click on "Fix this" at the bottom right corner of "Welcome to Admin Party!

![](https://github.com/FSO-PRICES/img/blob/master/21.jpg)

b.	Add an admin account. Data are freely selectable, but must be specified at the PriceAdmin Login.

2.	adjust the cors settings:
a.	http://localhost:5984/_utils/config.html

![](https://github.com/FSO-PRICES/img/blob/master/22.jpg)

b.	Change the following values in the "cors" section:
- with credentials: true
- with headers: accept, authorization, content-type, origin, referer, x-csrf-token
- with methods: GET, PUT, POST, HEAD, DELETE
- with origins: *

![](https://github.com/FSO-PRICES/img/blob/master/23.jpg)

- with „headers“, „methods“ and „origins“ click on „Add a new section“ at the very left end of the window: 

![](https://github.com/FSO-PRICES/img/blob/master/24.jpg)

![](https://github.com/FSO-PRICES/img/blob/master/25.JPG)

c.	In the «httpd» section:
- with enable_cors: true

At the end, the configuration looks like this:

![](https://github.com/FSO-PRICES/img/blob/master/26.jpg)