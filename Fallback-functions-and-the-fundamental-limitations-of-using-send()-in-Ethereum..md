(this document is a WIP. Will edit again later)

(or: How to effectively send ether around automatically in Ethereum)

Let's assume you have the following scenario:

You have a company running on Ethereum, and a dividend is to be paid (in Ether) to the owners. For simplicity, there is 100 owners. According to their portions, ether is divvied up and sent to each of them. This costs a lot of gas, but is taken out of the revenue that's been made by the company. Solidity has a feature, called the fallback function. It is triggered whenever there is no explicit function being called. When using send(), the fallback function is triggered. There is no discern between a normal address and a contract address. Most sends are working fine, until owner 11. Suddenly, all the gas gets gobbled up, and the transaction fails. No one gets paid.

What happened here is that owner 11 implemented a malicious piece of code. He used a contract address and in its fallback function implemented an infinite loop. All the gas gets used and thus it is not possible to send any money without removing owner 11 as a shareholder.

This was a fundamental problem to unilaterally trusting other pieces of code on Ethereum, especially when using send(). This was fixed as follows:

1) Send() does not forward gas anymore. It simply uses the hardcoded stipend. It's enough to send ether, but also enough to basically one extra thing in a fallback function.
2) If a send() call runs out of gas, it does not throw an error, it simply returns false() now.

Thus, you can now use send() safely in the above example. The malicious owner uses up the allotted gas, and it returns false. All the other transactions simply continue and everyone gets paid properly.

---

However, this paints a new problem. What if a contract is supposed to do something when money is sent to it? Using send() + fallback function is limited. You can't create layered sends in this way. In other words, tx.origin sends ETH to contract A. And now contract A needs to forward money to contract B. And now contract B needs to forward money to contract C and so forth. This isn't possible.