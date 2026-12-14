# Logins

## Cluster
The cluster accepts 2 distinct 16-bit login values using the KWP1281 login command.

The first login value is the SKC (secret key code), which is stored at EEPROM addresses $0CC-$0CD. This login is used to pair the cluster with an ECU. It varies from cluster to cluster for anti-theft purposes.

The second login value (50315) is hardcoded in ROM. A successful login allows RAM reads and EEPROM reads/writes outside of certain protected regions. It is probably meant to be used at the factory.

## CAN Gateway

The CAN Gateway accepts one login value. This value is stored at EEPROM addresses $13C-$13D and is typically 10777. A successful login activates a relay that connects the powertrain CAN bus to the OBD connector's CAN bus wires. The relay may stay open for up to 10 seconds. Sending a CAN frame with Id 0x220 on the powertrain CAN bus will reset the timeout to 10 seconds.
