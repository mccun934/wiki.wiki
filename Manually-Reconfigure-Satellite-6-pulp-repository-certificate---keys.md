# Intro
If you are unable to perform a full manifest refresh in your Satellite 6 and need immediate access to synchronize repositories on https://cdn.redhat.com you can utilize this series of manual steps to re-configure the repository to get access.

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
5. Copy that file to your Satellite
6. Install pulp-admin: [https://access.redhat.com/solutions/1295653](https://access.redhat.com/solutions/1295653)









