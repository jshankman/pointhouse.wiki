Here are some brief notes on how the server paradigm could be evolved and made easier to use.

## Randomly chosen server defaults

Lighthouse currently has vinumeris.com hard coded as a default suggested server, and the email address that pops up afterwards is also hard coded. This was put in just before beta in response to comments that it wasn't obvious what to do after creating a project. Although the FAQ/User Guide does discuss all this, people who are just playing around won't read it.

Now we have another server (run by Joe Schmid), we face the issue that most people will just accept the defaults. Therefore our next move should be:

*Have a list of servers in the client and randomly pick one for newly created projects*

It just means having a list of {server name, email address for submission, maybe policy string too}. For bonus points we could also pin the SSL key, to reduce reliance on the PKI.

This is a very easy and simple update.

## HTTP upload to servers

The most obvious upgrade is to eliminate the need to attach a file to an email and send it, which feels a bit old fashioned. There are various reasons why it's currently done this way and we'd need to solve them all before switching to HTTP upload:

1. If it's too easy to create/upload a project there can end up being lots of clutter on the server from throwaway test projects. Requiring human contact adds a bit of friction that washes out the testers from people really doing it. So we'd need some kind of expiry scheme where projects that are uploaded and don't get any pledges, or don't get pledges quickly enough, eventually get deleted to free up server resources. This might mean implementing issue #19 (allow projects to expire) although that task also includes auto-revocation of expired pledges, which is more complex.
2. Requiring email means the server operators know what their server is doing and can vet projects to wash out the ones that are obviously scams, illegal, etc. With automatic upload there's a risk someone makes a project like "Let's raise money to kill the president!" and gets the server operator in trouble. Even though server ops don't ever actually touch the money being raised, we don't want them to feel scared. We can resolve this point by having the server itself email the administrator with the description/title/target address in it, so projects the server operator doesn't feel happy with can be removed post-hoc.
3. Requiring email means the server op has an address and thus a way to contact the owner of the project in case something goes wrong or their project gets deleted, etc. Currently only pledges have contact details in them but projects don't. We could resolve this by allowing people to put name/email into the project file, this requires more UI.
4. Requiring email means project creators have a kind of ad-hoc tech support contact who can help them. I hope server ops won't need to do much/any tech support, but it's at least something. We can resolve this point by providing a forum where users can support each other. The current Google Group is OK but perhaps not ideal ... still, maybe this last point is overblown and doesn't matter much.

After fixing all this and switching to direct server upload, there would still be a hand maintained/hard coded server list.

## Automatic server discovery

Currently the process for running a server is: set one up, email Mike, he includes you in the list if you aren't obvious dodgy. The next step is to automate this. It means solving the following issues:

1. Servers are not very trusted, but they are trusted a bit. They can see pledge metadata like contact details and message. They can also see the tx, but that's required so the server can monitor the Bitcoin network to spot revocations. We can make servers be less trusted by encrypting the contact details and message. It would probably also simplify the client.