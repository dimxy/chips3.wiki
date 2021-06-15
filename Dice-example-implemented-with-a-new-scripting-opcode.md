### Concept of script extension with a new txrules opcode

In komodo we have been developing custom consensus (CC aka Antara) modules. They were actually daemon c++ core code extension modules implementing smart contract logic in komodo assets chain, like 'tokens', 'asset trading', 'dice betting', 'channels' etc 
The problem with that approach was that to upgrade a module a chain code rebuild and hardfork was needed.<br>
There has come up an idea to put CC validation code on chain, in transactions as some rule language to be interpreted by a virtual machine added to the chain core code.<br> 
This rule language should provide access to chain objects (which were also accessible in c++ CC modules), like any part of the current transaction, ability to load any transaction from the chain and also general chain data, like the height.
There could be different approaches where to put validation code of this rule language, one of those might be a standard script extended as a new opcode. So a rule expression is placed in the output scriptPubKey with the new opcode (OP_EVALTXRULES).<br>
We added this OP_EVALTXRULES opcode and a couple script templates to use it in the CHIPS code and started a CHIPS test chain with it.
As an example of the new opcode a dice betting rpc has been made.

### Dice RPC description 
The dice rpc using OP_EVALTXRULES opcode calls:<br>
* `dicefund mypk bettorpk hentropy amount`   - house funds bet
* `dicebet mypk housepk hentropy amount win:loss`    - bettor makes her bet and sets win:loss
* `diceclaim h|b mypk entropy-house entropy-bet utxo-house utxo-bet`  - house or bettor claims the win and should receive back own funds and the counterparty funds in win/loss ratio (if he won indeed). To claim as the house pass 'h', to claim as the bettor pass 'b' char.<br>

### Running CHIPS testnet node
Steps:<br>
Build a node for this repository: `https://github.com/dimxy/chips3/tree/txrule-poc`<br>
Start a node with this command: `./chipsd -testnet -addressindex=1 -txindex=1 -printtoconsole -addnode=3.136.47.223`<br>
Mine some coins with `generate 1 100000000` (note you need at least 2 blocks after the mined coinbases to use your coins because of coinbase maturity)