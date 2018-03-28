Welcome to the EOP-NetworkRestarter wiki!

The goal of this project is to allow a user to monitor their network connection and have this application disable/enable their NIC when the network goes down.

This is primarily due to myself using an Ethernet Over Power device which has network spikes which in some cases leaves me with no network access until I manually disable and re-enable the NIC through Network Connections.

When using this tool I was able to determine the key reason for my drops were intermittent high ping spikes > 2000ms.

Goals
- Add a ms response time upper limit
- Allow triggering of the NIC restart based on user defined conditions
- Logging warnings and attempt to provide an analysis

View:

