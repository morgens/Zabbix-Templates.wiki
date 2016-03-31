Welcome to the Zabbix-Templates wiki!

Right now there is only one template for **Richcomm Netmate Lite SNMP card**.

Requires: Zabbix 3.0 (contains value mappings)

This template is tested in a test and productuion environments on Crown 3KVA Smart and Crown 6KVA Smart UPS with Netmate Lite Mini SNMP cards. It works OK, but there are some issues in our environment, still basic Voltage and Load monitoring works as it should.

There are some triggers specified, you can easily turn them on in Zabbix. It is assumed that the normal frequency is 50Hz, and normal voltage is 220V. If your environment is different, you can always change this in triggers.

