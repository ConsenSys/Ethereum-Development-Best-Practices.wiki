# Architecture Designs.

Designing dapps can take several forms. There are, for example, important considerations in terms of how they interact with other dapps (for example, name/app registries or decentralized exchanges) and how they work with their state over time. In some cases, some modularity might be desired in the event that functionality needs to be upgraded in the future without having to copy over state re-register the dapp in registries (and so forth). Some of these designs will be detailed here. Names & designs are a WIP. Edit where you want to.

## Closed-system Dapp

This is the most simple form. A dapp that is one contract, and keeps all its state and functions within it.
Pros:
- Simple to understand & design for.
- Cheapest (no requirement to talk to other contracts).
Cons:
- Immutable functionality. Once published there is no way to change behaviour.

## Closed-system Dapp with modularity on the edges.

This is similar to above. The app can function on its own, but chooses to engage with other contracts. It is not required, but adds additional functionality. A typical example is app/name registries. Another example is a sub-currency that chooses to use a decentralized exchange like etherex (where it is required to notify the dex in the event that tokens have been deposited in its account).

Same pros & cons as above, but usually these contracts are designed such that the owners can swop out or change various things in the contracts it interacts with. For example, changing a name in the app registry, or using a new decentralized exchange. The core contract stays immutable.

### Hooks.

The dapps on the edges exist on their own. In some of these cases hooks are required in your dapp to interact with them. The edge dapp is not responsible and doesn't want to be responsible to keep track of what happens in other dapps. If it was conferred new capability or tokens, it needs to be notified. EtherEx is a good example of a hook. In a sub-currency dapp, the ether-ex dapp can be given tokens, and can then use them (by virtue of interacting with the sub-currency). But EtherEx doesn't know about it. The important thing about hooks is that, again, it doesn't need to exist. The dapp can function without it... otherwise it just a normal required transaction, interaction. Another sub-currency dapp hook could be it reporting information to a sub-currency registry. For example, if its nominal supply changes, it must notify the registry so that its information is correct.

## Multi-contract & Multi-state

This is most likely what most complex dapps will look like. Concerns are separated in terms of functionality. Some parts are supposed to exist longer than others. They are dependent on each other for functionality. It's more an ecosystem, with potentially different interfaces to it.

An example is a prediction market that consists of multiple oracles that reveal information & contracts that sell & manage the shares of events. Another example is a game where the game world might consists of a tile per contract scheme, and then confers rights to other contracts to change the tile according to some game rules.

Pros:
- Modularity. For example, you don't have to build a future-proof token management system for selling shares in a prediction market, as it is expected to have a time limit. If new functionality is wanted, it can start with new bets.
Cons:
- More expensive due to modularity.

## State-ful contract + Stateless functions.

This is a design paradigm that is focused on future proofing state. Since a contract is made up of both its functions and its state, it is immutable once published. Somewhere in the future, new functionality might be desired. One option is to copy state across (which will be expensive), or design a dapp in which its functionality is split into a separate contract. In other words, one contract simply keeps state and has very minimal functionality (that modifies this state), while the rest of the functionality is conferred to another contract. State changes are only allowed when it is passed from this specific contract.

For example, a token-based community has a core: it's token balances. Apps are built on top of these for the token-based community. To interact with it, it goes through administrator contract (the stateless functions contracts). In the future it wants to upgrade its administrative functions and thus votes to swop out the current administrator functions for a new one. An admin contract even has rules on how itself can be swopped out and by whom.

The stateless functions means that it can be used for any state-ful contract. Thus only one admin contract would have to be published and can be used by anyone. It acts sort of like a gatekeeper that has certain rules and asks the cores it talks to for permissions.

Another example of this design paradigm is something like Republic of DOUG: a DAO management system. It has a hub that has pointers to spokes that can do various additional functionalities. However, it is not entirely similar, since the spokes have state.

Pros:
- Extreme modularity. The core state contract should never have to change [besides pointing to its admin contract].
- Future proof.

Cons:
- Possible incompatibility. Some dapps assume that both are in the same contract, and thus could have potential issues (in terms of who msg.sender is for example when interacting with external dapps).
- Potentially more expensive over time than copying state over.