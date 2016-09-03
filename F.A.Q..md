**W.i.P**

**Q:** How to get this working on iOS?  
**A:**  
> use trustme or ssl-kill-switch 2 to disable ssl certification  
> use fiddler as proxy or openvpn to redirect traffic  
> need redirect from "https://pgorelease.nianticlabs.com/plfe/rpc" to your endpoint  
credits: icdance

**Q:** My install fails on node-protobuf.  
**A:** You most likely don't have google protobuf installed or their is a chance that the latest commit are broken.

**Q:** How can I spawn pokemon?  
**A:** Currently the only way to spawn them is to use `/spawn [playername] [pokemon] [amount]` random encounters is not enabled yet.

**Q:** How can I add pokestops and gyms?  
**A:** Currently this has a seperate branch called `api` download those files and place it in the root of your webserver.
