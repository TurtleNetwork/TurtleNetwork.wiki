# Getting started with developing Smart Accounts
## Setting up pywaves to interact with TN-testnet
```
import pywaves as pw
pw.setNode('https://apitnetworktest.blackturtle.eu', 'TurtleNetwork', 'l')
account = pw.Address(seed='insert your tn seed here')
```
## Some basic smart account examples
With the below code snippet we disallow a certain transaction to happen from the account. case t:Transaction maps with a normal transfer transaction, all other kind of transactions still work. (Important to override with a new script later)

**DONT put SetScriptTransaction on false when you want to keep changing or updating the script**

**DONT put Transaction on false when you want to keep changing or updating the script, this will prevent all transactions**

```
scriptsource = 'match tx { \n' + \
'  case t:TransferTransaction => false\n' + \
'  case _ => true\n' + \
'}'
```

In case we would like to prevent more types we add more 'case' to the script.
Possible kinds of transactions are: Order, ReissueTransaction, BurnTransaction, MassTransferTransaction, ExchangeTransaction, TransferTransaction, SetAssetScriptTransaction, IssueTransaction, LeaseTransaction, LeaseCancelTransaction, CreateAliasTransaction, SetScriptTransaction, SponsorFeeTransaction, DataTransaction

This means if we also want to exclude BurnTransactions, we can just create a script like below:
```
scriptsource = 'match tx { \n' + \
'  case t:TransferTransaction => false\n' + \
'  case t:BurnTransaction => false\n' + \
'  case _ => true\n' + \
'}'
```

We could also limit the minimal or maximal amount a transaction need to have. In case we want to make sure each TransferTransaction is bigger then a certain amount, we can use below code example. In the code our amount need to be bigger then 10. 
```
scriptsource = 'match tx { \n' + \
'  case t:TransferTransaction => t.amount > 10\n' + \
'  case _ => true\n' + \
'}'
```

We could also limit the transaction based on the amount of TN a certain account has inside it's wallet. In our case we will limit the the transaction if the TN is below a certain amount.
```
scriptsource = 'match tx { \n' + \
'  case t:TransferTransaction => wavesBalance(t.recipient) > 10000000000000000\n' + \
'  case _ => true\n' + \
'}'
```

## A full example code

```import pywaves as pw


pw.setNode('https://apitnetworktest.blackturtle.eu', 'TurtleNetwork', 'l')

account = pw.Address(seed='insert seed here')
print(account)
scriptsource = 'match tx { \n' + \
'  case t:TransferTransaction => false\n' + \
'  case _ => true\n' + \
'}'

print(account.setScript(scriptsource,txFee=1400000))


print(account.sendWaves(pw.Address(address='3XrUtvRZ6LLU8F2wwkuDffwTuLUNcpnjthB'),1000,txFee=5000000))
```

The send transaction will fail since we told if we send a transactions, it's false. So the transaction is denied.