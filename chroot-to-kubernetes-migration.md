## Overview
A wiki to identify considerations for a migration from a chroot based deployment to a kubernetes based deployment. 

## Potential areas of impact

- IP addresses: in chroot, oxauth connects to LDAP via localhost, so bootstrap LDAP connection properties will need to be updated when migrating to kubernetes. Also, the IP Address is in the chroot `httpd.conf` Listen directive

- Cache Refresh… which uses the file system to store snapshots

- Private key access

- Is the chroot one instance, or a clustered deployment (using Cluster Manager)?
