Welcome to the Lighthouse wiki!

# Technical design FAQ

The [Lighthouse design document](https://github.com/vinumeris/lighthouse/blob/master/docs/Design%20doc.md) goes into a lot of detail about how the overall design works. This document addresses the most frequent questions about the design, but if you would like to learn more about the rationale, please start there.

#### Why does Lighthouse use servers instead of a distributed hash table?

DHTs are a way to build peer to peer networks that store key/value pairs, with a handful of servers holding the data at any one time. DHTs are rare: BitTorrent uses one, but most internet protocols don't.

There are several reasons why Lighthouse avoids DHTs:

1. LH servers do more than just store raw data. They also check pledges to keep a running status of the project, block pledges that would result in over collection, and ensure that only project owners can see certain kinds of data like people's email addresses and pledges. In future they are likely to email people when project status changes in some way. For this reason they are not directly implementable with regular DHT nodes. Some of these features can be moved to the client, for example by using encryption instead of the server deleting data, but others cannot.

2. DHTs are very complicated, fragile and other projects being developed in parallel to Lighthouse which use them (e.g. BitSquare, Coinffeine, OpenBazaar) have encountered a lot of reliability problems with them. Lighthouse uses an old fashioned approach that is simple and robust.

3. It doesn't affect decentralisation much - the web also has a simple client/server architecture, and yet the web is clearly a decentralised system. Requiring people who want to publish web pages to either run or pick a server didn't seem to hurt it.

Mostly when people ask this question, what they actually want is a transparent user experience where people don't have to think about what server to use. Future iterations of the Lighthouse technology can make servers easier to run, discover and use, without trying to drop in an entire DHT library. Incremental improvement can get us the same user experience without the technical risk.

