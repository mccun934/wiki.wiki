If you took a database backup of postgres+mongo and restored it on a running Katello instance you will be missing all the synced content in /var/lib/pulp

To get this content back you have to perform the following:

1) Reset the scratchpad mongo field to tell pulp to re-sync metadata, Download and execute this script on your Katello server

```
# wget http://people.redhat.com/~mmccune/reset-resync-flag.bash
# chmod +x ./reset-resync-flag.bash 
# ./reset-resync-flag.bash 
MongoDB shell version: 2.6.11
connecting to: pulp_database
WriteResult({ "nMatched" : 178, "nUpserted" : 0, "nModified" : 178 })

Re-syncing any Repository will now force a re-download of the metadata to ensure new content is synced
```

2) Mass switch all repos to "On Demand" via hammer. Update to reflect the Org Id you wish to repair:

```
#  for i in $(hammer repository list --organization-id 1 | grep -e "^[[:digit:]]" | awk '{print $1}' | sort -n); do hammer repository update --id $i --download-policy 'on_demand' --organization-id 1; done
```

3) Resync repos you wish to repopulate via hammer or the UI

4) force Pulp to re-download RPMs via the following command: pulp-admin repo download --verify-all -

```
# pulp-admin repo download --verify-all --repo-id=<REPO-ID for Library repos>
```
At this point the content should be available, any Content Views may need to be republished and promoted.