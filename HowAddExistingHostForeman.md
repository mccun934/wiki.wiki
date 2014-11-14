## How to Add an already running host to Katello, Foreman or Satellite 6

Download this simple bash script written by https://gist.github.com/stbenjam

`
    # wget https://raw.githubusercontent.com/mccun934/playpen/master/bin/add-host.bash

    # chmod +x ./add-host.bash
`

Execute the script as follows:

`
# ./add-host.bash <your katello/foreman/satellite server FQDN>
# cp ./puppet.conf /etc/puppet.conf
# Run puppet agent --test --waitforcert 30 
`

* On Foreman, go to 'Infrastructure / Smart Proxies' and click on the relevant proxy, select Certificates
* Sign the puppet certificate

Alternatively, add something like *.example.com to /etc/puppet/autosign.conf on the smart proxy






