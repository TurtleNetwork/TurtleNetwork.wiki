# Getting started with developing Smart Accounts
## Setting up pywaves to interact with TN-testnet
``
import pywaves as pw
pw.setNode('https://apitnetworktest.blackturtle.eu', 'TurtleNetwork', 'l')
account = pw.Address(seed='insert your tn seed here')
``
# Some basic smart account examples

``scriptsource = 'match tx { \n' + \
'  case t:Transaction => false\n' + \
'  case _ => true\n' + \
'}'``
