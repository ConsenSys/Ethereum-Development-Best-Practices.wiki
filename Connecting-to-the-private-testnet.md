ConsenSys operates an Ethereum testnet you can use for deploying and testing your applications.

It runs on the networkid 99107 and has two persistent nodes with the urls:

Listening node:
`enode://a0c564c380ea000dde17e6ed7075655959df8ac06e779fb62e13f09725458599321f483050d8481d7d85e2ce2f0e000deb1cc1efe0307cd3d7b655474844d2d2@52.10.133.51:30301`

Mining node:
`enode://f40760dc1a2d765f342c56c8cd03b973bde761f290dc3d6893f3143c00ed8871c373628be6d61b985252cc8f260314784db0ab9484642ab0b75c39d84ce333ab@52.10.133.51:30300`

### Connecting

Run `geth` with the parameters
```
--networkid=99107 --bootnodes="enode://a0c564c380ea000dde17e6ed7075655959df8ac06e779fb62e13f09725458599321f483050d8481d7d85e2ce2f0e000deb1cc1efe0307cd3d7b655474844d2d2@52.10.133.51:30301 enode://f40760dc1a2d765f342c56c8cd03b973bde761f290dc3d6893f3143c00ed8871c373628be6d61b985252cc8f260314784db0ab9484642ab0b75c39d84ce333ab@52.10.133.51:30300"
```

### ETH Faucet

The testnet has a faucet that's useful for acquiring ether without needing to mine. Simply run

`curl -X POST -d 'address=<recipient>' http://testnet.consensys.net/faucet`

and you will receive %0.01 of the current balance or 50 ETH, whichever is less. This is rate limited to 10x an hour
You can also request specific amounts by adding the amount query

`curl -X POST -d 'address=<recipient>&amount=<amount>' http://testnet.consensys.net/faucet`

This responds with the wei amount sent or "Rate limit exceeded"