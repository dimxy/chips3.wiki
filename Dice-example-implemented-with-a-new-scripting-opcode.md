### Concept of script extension with a new txrules opcode

In komodo we have been developing custom consensus (CC aka Antara) modules. They were actually daemon c++ core code extension modules implementing smart contract logic in komodo assets chain, like 'tokens', 'asset trading', 'dice betting', 'channels' etc 
The problem with that approach was that to upgrade a module a chain code rebuild and hardfork was needed.<br>
There has come up an idea to put CC validation code on chain, in transactions as some rule language to be interpreted by a virtual machine added to the chain core code.<br> 
This rule language should provide access to chain objects (which were also accessible in c++ CC modules), like any part of the current transaction, ability to load any transaction from the chain and also general chain data, like the height.
There could be different approaches where to put validation code of this rule language, one of those might be a standard script extended as a new opcode. So a rule expression is placed in the output scriptPubKey with the new opcode (OP_EVALTXRULES).<br>
We added this OP_EVALTXRULES opcode and a couple script templates to use it in the CHIPS code and started a CHIPS test chain with it.
As an example of the new opcode a dice betting rpc has been made.

### Dice RPC description 
The dice sample using OP_EVALTXRULES opcode allows to make bets against the house with specified odds and claim the win.
To randomise wins/loss both the house and bettor should provide hashed entropies (which when combined will create the random). Later both should reveal the original entropy values which will be checked by the validation code.
The validation for wins/loss is placed into dicefund and dicebet output
The dice rpc  calls:<br>
* `dicefund mypk bettorpk hentropy amount`   - house funds bet
* `dicebet mypk housepk hentropy amount win:loss`    - bettor makes her bet and sets win:loss ratio. hentropy must be a uint256 value as hex string (64 hex chars)
* `diceclaim h|b mypk entropy-house entropy-bet utxo-house utxo-bet`  - house or bettor claims the win and should receive back their own funds and the partner's funds in win/loss ratio (if he has won indeed). To claim as the house pass 'h', to claim as the bettor pass 'b' char. If you are not the winner diceclaim would return error
* `dicehentropy entropy-hex` helper to get hash from an entropy value. Entropy value must be uint256 in hex (64 hex chars) <br>

### Running CHIPS testnet node and using dice RPC
Steps:<br>
* Build a node for this repository: `https://github.com/dimxy/chips3/tree/txrule-poc`
* Start a node with this command: `./chipsd -testnet -addressindex=1 -txindex=1 -printtoconsole -addnode=3.136.47.223`
* Mine some coins with `generate 1 100000000` (note you need at least 2 blocks after the mined coinbases to use your coins because of coinbase maturity)
* Send some coins to yet another address in your wallet (you need two accounts with some coins as a house and bettor)
* Use dice rpcs described above. Instead you may also use the testdice.py python script ()

### Running testdice.py
You need python3 and at least json lib installed to run the test.<br>
Obtain two pubkeys from the addresses in your node wallet with command `chips-cli -testnet validadateaddress address`.<br>
Open test/testdice.py with a editor and change variables housepk and bettorpk to your pubkeys.<br>
Save and run the test with `python3 ./testdice.py`<br>
You may play with other params like odds in the test code

More info about the implementation is here [Extension of consensus with DSL language](https://github.com/dimxy/komodo/wiki/Extension-of-consensus-with-DSL-language-with-access-to-transaction-properties-and-chain-objects)