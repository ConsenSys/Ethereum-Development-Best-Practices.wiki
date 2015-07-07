(work in progress)

(or: How to effectively send ether around automatically in Ethereum)

## Intro

Fallback functions are triggered when the function signature does not match any of the available functions in a contract. For example, if you do address.call(bytes4(bytes32(sha3("thisShouldBeAFunction(uint,bytes32)"))), 1, "test"), then the EVM will try to call "thisShouldBeAFunction" at that address. If it does not exist, then the fallback function is triggered.

send() specifies a blank function signature and thus it will always trigger the fallback function if it exists.

##Abuse?

Let's assume you have the following scenario:

You have a company running on Ethereum, and a dividend is to be paid (in Ether) to the owners. For simplicity, there is 100 owners. According to their portions, ether is divvied up and sent to each of them. This costs a lot of gas, but is taken out of the revenue that's been made by the company. When using send(), the fallback function is triggered. There is no discern between a normal address and a contract address in the EVM. Most sends are working fine, until owner 11. Suddenly, all the gas gets gobbled up, and the transaction fails. No one gets paid.

What happened here is that owner 11 implemented a malicious piece of code. He used a contract address and in its fallback function implemented an infinite loop. All the gas gets used and thus it is not possible to send any money without removing owner 11 as a shareholder.

## Fix

This was a fundamental problem to unilaterally trusting other pieces of code on Ethereum, especially when using send(). This was fixed as follows:

1) Send() does not forward gas anymore. It simply uses the hardcoded stipend (2300 gas). It's enough to send ether, but also enough to basically do one additional small operation. You can't do another value transfer (it costs 9000 gas) and you can't do things like storing variables.
2) If a send() call runs out of gas, it does not throw an error, it simply returns false().

Thus, you can now use send() safely in the above example. The malicious owner uses up its allotted gas stipend, and it returns false. All the other transactions simply continue and everyone gets paid properly.

---

## Additional problems.

However, this paints a new problem. 

What if a contract is supposed to do something when money is sent to it? Using send() + fallback function is limited. You can't create layered sends in this way. In other words, tx.origin sends ETH to contract A. And now contract A needs to forward money to contract B. And now contract B needs to forward money to contract C and so forth. This isn't possible. 2300 gas is sent with the stipend and does not have enough gas to even issue another send(). Even if it did, it can only supply the stipend with gas, it itself has at that point in the stack. ie, it would just reduce over time, limiting how deep you can do layered sends().

## Workaround?

There is a workaround. You must use call(), sending along ether, whilst doing so. call() does forward gas. So, to send ether automatically around, whilst still working like "send()", you would do the following call instead:

address.call.value(<wei>)();

This sends wei to any address (normal or contract). If there is a fallback function, it is triggered as well. However, as you might realise by now, this opens up the possibility of a vulnerability.