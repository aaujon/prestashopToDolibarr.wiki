
# What's working #
* synchronization of clients : clients are created as thirdparties in Dolibarr and the delivery address is created as a contact address linked to the thirdparty.
* synchronization of products

# FAQ #
## I get Fatal error: Class 'SoapClient' not found ##
You need the soap PHP module installed on your server. If you run on Linux, just install php-soap.

# TODO list #

* Translate code into english
* i18n
* rewrite cron
* synchronize orders : basic synchronization : need to be sure status update are well synchronized
* use ajax for long synchronisation

