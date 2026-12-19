---
draft : true
title : "Run the careless chain"
weight : 2
chapter : false
pre : " <b> 5.2  </b> "
---


#### Run it

1. **Test** tab → **Test** (any event JSON works).
2. Expand **Details**.

![Both chains allowed](/images/5-lab3/02-test-careless-both-allowed.png)

#### The blast radius

+ `chain_without_source_identity` is **ALLOWED**. Anyone who can reach hop 1 can reach hop 2 without saying who they are.
+ In CloudTrail, hop 2 only shows `assumed-role/careless-lab-chain-target-role/careless-lab-chain`. That session name was chosen by the caller and proves nothing.
