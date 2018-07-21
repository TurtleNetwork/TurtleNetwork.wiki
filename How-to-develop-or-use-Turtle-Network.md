# Best ways to connect to Turtle Network
## Pywaves
[Pywaves](https://github.com/PyWaves/PyWaves) is a python wrapper around Waves and there forks.
To get started with Pywaves for Turtle Network it's important to set the correct settings. The char 'L' is used for the mainnet. For testnet we use 'l'. 

`import pywaves as pw`

`pw.setNode('https://privatenode.blackturtle.eu', 'Turtle Network', 'L')`

## WavesJ
[WavesJ](https://github.com/wavesplatform/WavesJ) is a java library around Waves and there forks. To connect to a different node to reach Turtle Network use next piece off code.

`Node node = new Node("https://privatenode.blackturtle.eu");`

Important when doing any address creation or transfer it's needed to specify the scheme, 'L' for mainnet, 'l' for testnet.
# Marketdata information
* Mainnet: https://marketdata.blackturtle.eu/
* Testnet: not available

# Public node to use

* Mainnet: https://privatenode.blackturtle.eu
* Testnet: http://apitnetworktest.blackturtle.eu

# Network char to use

* Mainnet: 'L'
* Testnet: 'l'