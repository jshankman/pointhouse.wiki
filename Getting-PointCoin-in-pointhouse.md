# Where's my coin?

By design, pointhouse is functions as a lighthweight wallet node. As such, there is currently **no mining functionality** when running pointhouse. You might be then wondering "how am I supposed to pledge coin if I can't mine any?" Testing has shown that pointhouse can receive transactions from nodes on the network running pointcoind. Until additional enhancements are made to the pointhouse wallet, the easiest way to get spendable coin in pointhouse is as follows:

1. Mine PointCoin from a node running **pointcoind**   
2. Utilize [spend.go](http://bitcoin-class.org/pages/project1.html) as defined to send coins from your **pointcoind** wallet to your **pointhouse** wallet   
3. Use your coins however you like!