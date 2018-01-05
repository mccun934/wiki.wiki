# Intro
If you are unable to perform a full manifest refresh in your Satellite 6.2 and need immediate access to synchronize repositories on https://cdn.redhat.com you can utilize this series of manual steps to re-configure the repository to get access.

# Steps
1. Obtain the latest subscription manifest by re-downloading it from access.redhat.com
2. Expand the manifest:
```
# unzip manifest_89908234sa234-j980-34345-f234a-e2345a23426.zip
# unzip consumer_export.zip
```
3. Find entitlement certificate JSON for product you wish to sync:
```
# cd export/entitlements
# grep --with-filename "Red Hat Enterprise Linux" *
# cat f2da5e425dfa42d7b1e49c80c4f80e42.json |json_reformat 
```
Look for the serial id:
```
            "id": "8a99f98a527a5bc701527e84e6f704cb",
            "serial": {
                "id": 955001819050386262,
```
4. Match that to the Entitlement Certificate:
```
ls ../entitlement_certificates/955001819050386262.pem 
../entitlement_certificates/955001819050386262.pem
```
5. Copy that file to your Satellite, to a directory you are sure the Apache user can read (check SELinux and file perms)
6. Install pulp-admin: [https://access.redhat.com/solutions/1295653](https://access.redhat.com/solutions/1295653)
7. Update repo you wish to sync to use the certificate + key (they are all in one file):
```
#  pulp-admin rpm repo update --feed-cert /etc/temp-certs/2573587267748469775.pem --feed-key /etc/temp-certs/955001819050386262.pem --repo-id ExpiredManifest-Red_Hat_Enterprise_Linux_Server-Red_Hat_Enterprise_Linux_7_Server_RPMs_x86_64_7Server
```
8. Synchronize the repository as usual

### NOTE: If you then later successfully re-import a new Subscription Manifest, this configuration will be overriden







