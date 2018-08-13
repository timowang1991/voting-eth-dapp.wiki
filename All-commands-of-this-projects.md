```
brew install npm
brew upgrade node

npm i npm -g
npm -v   # v6.3.0

node -v  # v8.11.1

mkdir voting-eth-dapp
cd voting-eth-dapp/
npm init
npm i -s web3@0.20.2 solc

npm i -g truffle
npm i -g webpack

cd voting-eth-dapp/

node
> var Web3 = require('web3')
> var web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));
> web3.eth.accounts

cd voting-eth-dapp/
touch Voting.sol

$ cd voting-eth-dapp/
$ node

> code = fs.readFileSync('Voting.sol').toString()
> solc = require('solc')
> compiledCode = solc.compile(code)

> var abiDefinition = JSON.parse(compiledCode.contracts[':Voting'].interface)
> var VotingContract = web3.eth.contract(abiDefinition)
> var byteCode = compiledCode.contracts[':Voting'].bytecode
> var deployedContract = VotingContract.new(['Alson','Ben','Chary','Chris','Cloe','Daly','Eric','Grace','Han-Qi-Wang','Ian-Su','Jim-Ho','Joanna','Joey','Kate','Meng-Gen','Randy','Samuel','Timo','Titan','Tony','Vicky'],{data: byteCode, from: web3.eth.accounts[0], gas: 4700000})
> deployedContract.address

> contractInstance = VotingContract.at(deployedContract.address)
> contractInstance.voteForCandidate('Alson', {from: web3.eth.accounts[0]})
> contractInstance.totalVotesFor('Alson').toString()
```