If you took a database backup of postgres+mongo and restored it on a running Katello instance you will be missing all the synced content in /var/lib/pulp

To get this content back you have to perform the following:

1) Reset the scratchpad mongo field to tell pulp to re-sync metadata:

```
testing
```