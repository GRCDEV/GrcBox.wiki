This example explains how to make a VoIP call from vehicle to vehicle using [Linphone](http://www.linphone.org/) and the GRCBox.

First, make sure your GRCBox has loaded these modules:

```
nf_conntrack_sip
nf_nat_sip
```
These modules are required to perform a Sip call between _nated_  nodes.

Once your device is connected to the GRCBox go to the GRCBoxRules application, open it and check that your interfaces are configured correctly, mine looks like this: