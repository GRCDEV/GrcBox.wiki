This example explains how to make a VoIP call from vehicle to vehicle using [Linphone](http://www.linphone.org/) and the GRCBox.

First, make sure your GRCBox has loaded these modules:

```
nf_conntrack_sip
nf_nat_sip
```
These modules are required to perform a Sip call between _nated_  nodes.

Once your device is connected to the GRCBox go to the GRCBoxRules application, open it and check that your interfaces are configured correctly, mine looks like this:
![Screenshot of GRCBoxRules Application](http://www.grc.upv.es/software/grcbox/CapturaGRCBoxRulesIfaces.png)

Now, go back to the rules tab and click on the add button to add a new rule. A rule for SIP packets looks like this:
![](http://www.grc.upv.es/software/grcbox/CapturaGRCBoxRulesRule.png)

You have to define the rule on both devices.

Now, in any of your devices make a VoIP call using Linphone to the _external ip address_ of the remote GRCBox. You can check it on the Ifaces tab of the GRCBoxRules application of the remote node. Mine looks like this:
![](http://www.grc.upv.es/software/grcbox/LinphoneCall.png)

After making the call the remote phone should start ringing. 

**Just talk!**