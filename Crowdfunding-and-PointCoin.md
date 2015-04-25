# Crowdfunding and PointCoin

## What are assurance contracts?
An assurance contract is a type of contract that is used for the creation/development of a public good/service. Usually, when someone begins describing an assurance contract, the first example that comes to mind is building a lighthouse. A lighthouse is clearly a public good that all members would benefit from. However, lighthouses are too expensive for the average individual to fund entirely. A possible way to then build the lighthouse is for everyone to pledge money to a common goal; we'll refer to this as crowdfunding. Other examples of the implementation of crowdfunding can be found by viewing services like Kickstarter and Indiegogo.

## What's wrong with regular crowdfunding?
When dealing with a traditional currency, we note that crowdfunding falls victim to potential issues with trust. The following two thoughts are things that can make funders weary of pledging money to a project:    

1. **What happens to my money if the goal isn't met?** With traditional currency, your money is gone as soon as you pledge it. Unless the project author has a guarantee that your money will be returned if the project isn't 100% funded, you are out of luck (and potential out a lot of money).    
2. **Is my money being spent on its intended purpose?** Once your money is pledged to the project, you must rely on trust that it is being spent for the appropriate thing. Unfortunately, the project head might mismanage the funds pledged. As a backer of a project, you only want your money to be spent for its intended purpose.

## PointCoin and Crowdfunding
Due to the PointCoin protocol, many of the issues found above vanish. The following content aims to describe how crowdfunding works in PointCoin and the next section will describe how this protocol remedies the above issues. Please note, the following content assumes a basic understanding of the PointCoin protocol.    

The main idea to come away with is the use of having multiple users pledge inputs to a single output in a PointCoin transcation. By implementing the SIGHASH_ALL and SIGHASH_ANYONECANPAY flags in the locking script for a PointCoin transaction, we can allow multiple users to add inputs to a transaction with a single output. Additionally, due to the nature of the protocol, a transaction will not be valid until the sum of the inputs matches that of the outputs. As such, until a project is 100% funded, none of the backers will lose any money.    

As noted, we no longer have to worry about the two previously mentioned issues of trust. Due to the protocol, a backer won't lose any money as a transaction will only be valid on the network (and thus spent) once it is 100% funded (sum of the inputs = sum of the outputs). This means that we never lose money if the project isn't fully funded and we don't have to worry about the mis-appropriation of funds. Unfortunately, this doesn't project the backer from the project head mismanaging funds once the project is fully funded. This detail lies in the ability of a backer to trust a project, which PointCoin cannot fix.

## Pointhouse

So you now want to use PointCoin to fund projects. You might be wondering "how am I supposed to do that?" By following the instructions in this [wiki](https://github.com/jshankman/pointhouse/wiki) and the Pointhouse [readme](https://github.com/jshankman/pointhouse/), you'll be able to crowdfund to your hearts content!

## Ligthouse
Pointhouse is a fork of the Lighthouse project developed by Vinumeris that runs on the PointCoin network. As such, nearly all information in regards to Pointhouse is identical to that of Ligthouse. For more information on Lighthouse, its features/protocol and Vinumeris, please refer to [Vinumeris' web-portal](https://www.vinumeris.com/lighthouse).    

## Further Reading and Sources
For more information regarding how crowd-funding, or assurance contracts, work in PointCoin, please refer to the follow material:    

1. [Kickstarter in Bitcoin](https://curiosity-driven.org/bitcoin-contracts#kickstarter)    
2. [Assurance Contracts in Bitcoin](https://en.bitcoin.it/wiki/Contracts#Example_3:_Assurance_contracts)    
3. [Game Theory, Assurance Contracts, and Crowdfunding with Bitcoin](http://www.ariannasimpson.com/blog/game-theory-assurance-contracts-and-crowdfunding-with-bitcoin)
4. [My Presentation on PointCoin and Pointhouse](https://docs.google.com/presentation/d/1Q1cZMRbsiUSaTvIWiU12wvzLGEbMeoM9GEIKSCg67Yc/edit)