Here are some brief notes on how the server paradigm could be evolved and made easier to use.

## Randomly chosen server defaults

Lighthouse currently has vinumeris.com hard coded as a default suggested server, and the email address that pops up afterwards is also hard coded. This was put in just before beta in response to comments that it wasn't obvious what to do after creating a project. Although the FAQ/User Guide does discuss all this, people who are just playing around won't read it.

Now we have another server (run by Joe Schmid), we face the issue that most people will just accept the defaults. Therefore our next move should be:

*Have a list of servers in the client and randomly pick one for newly created projects*

It just means having a list of {server name, email address for submission, maybe policy string too}. For bonus points we could also pin the SSL key, to reduce reliance on the PKI.

This is a very easy and simple update.

## HTTP upload to servers

The most obvious upgrade is to eliminate the need to attach a file to an email and send it, which feels a bit old fashioned. There are various reasons why it's currently done this way and we'd need to solve them all before switching to HTTP upload:

1. If it's too easy to create/upload a project there can end up being lots of clutter on the server from throwaway test projects. Requiring human contact adds a bit of friction that washes out the testers from people really doing it. So we'd need some kind of expiry scheme where projects that are uploaded and don't get any pledges, or don't get pledges quickly enough, eventually get deleted to free up server resources. This might mean implementing [issue 19](https://github.com/vinumeris/lighthouse/issues/19) (allow projects to expire) although that task also includes auto-revocation of expired pledges, which is more complex.
2. Requiring email means the server operators know what their server is doing and can vet projects to wash out the ones that are obviously scams, illegal, etc. With automatic upload there's a risk someone makes a project like "Let's raise money to kill the president!" and gets the server operator in trouble. Even though server ops don't ever actually touch the money being raised, we don't want them to feel scared. We can resolve this point by having the server itself email the administrator with the description/title/target address in it, so projects the server operator doesn't feel happy with can be removed post-hoc.
3. Requiring email means the server op has an address and thus a way to contact the owner of the project in case something goes wrong or their project gets deleted, etc. Currently only pledges have contact details in them but projects don't. We could resolve this by allowing people to put name/email into the project file, this requires more UI.
4. Requiring email means project creators have a kind of ad-hoc tech support contact who can help them. I hope server ops won't need to do much/any tech support, but it's at least something. We can resolve this point by providing a forum where users can support each other. The current Google Group is OK but perhaps not ideal ... still, maybe this last point is overblown and doesn't matter much.

After fixing all this and switching to direct server upload, there would still be a hand maintained/hard coded server list.

## Automatic server discovery

Currently the process for running a server is: set one up, email Mike, he includes you in the list if you aren't obvious dodgy. The next step is to automate this. It means solving the following issues:

1. Servers are not very trusted, but they are trusted a bit. They can see pledge metadata like contact details and message. They can also see the tx, but that's required so the server can monitor the Bitcoin network to spot revocations. We can make servers be less trusted by encrypting the contact details and message. It would probably also simplify the client. This is covered in [issue 111](https://github.com/vinumeris/lighthouse/issues/111).
2. Servers also have the ability to provide a download of the project file. This is convenient for people who are using simple content hosting platforms to do marketing, like a blog, but who don't have the ability to nicely host arbitrary files. But it's less safe: a malicious server could switch out your project for one that looks the same but has the thief's target address. We'd need to educate users not to just link to the server for project downloads, if an unvetted server was discovered automatically. Alternatively, we can solve this by getting users to digitally sign their projects with a certificate, [issue 54](https://github.com/vinumeris/lighthouse/issues/54). But it's probably easier to just tell the user to distribute the project file themselves.
3. Servers would need an addr-like mechanism to advertise themselves in a peer to peer manner. The client's hard coded list then becomes a list of seed nodes which are used to fetch info about other servers. So it'd have to be designed and built. This is how Bitcoin does it, though it's susceptible to flooding and sybil attacks. Someone could run one server and give it 10,000 names and suddenly he's always being picked for every project upload. We already require SSL though, and it's easy to use CA certs to impose some basic cost on creating multiple identities, so this might be a good enough deterrent. If we were to forbid CA's that give out certs for free, we could impose a small cost on being a sybil for very little code. Fancier schemes like Bitcoin proof of sacrifice or anonymous passports could be considered too.
4. The client needs to check that the server is actually online and usable, when the project is created. Bitcoin addr broadcasts are often full of junk. This is [issue 107](https://github.com/vinumeris/lighthouse/issues/107).

## Remove the CA cert requirement

Let's imagine we don't use CA certs as a simple anti-sybil measure. Then we can allow servers to create a self signed SSL cert, and pin the key in the project file. This makes running a server easier to set up. 

This is [issue 93](https://github.com/vinumeris/lighthouse/issues/93).