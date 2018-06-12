You can use bot if you want to use in scripts. 

```
usage: python3 plugins/shuffle/bot.py [-h] [--testnet] -P PORT -S SERVER
              [-A {1000000.0,100000.0,1000.0}] [-F FEE] -K KEY -N NEW_ADDRESS
              -C CHANGE

CashShuffle bot

optional arguments:
  -h, --help            show this help message and exit
  --testnet             Use Testnet
  -P PORT, --port PORT  cashshuffle server port
  -S SERVER, --server SERVER
                        cashshuffle server port
  -A {1000000.0,100000.0,1000.0}, --amount {1000000.0,100000.0,1000.0}
                        amount to shuffle
  -F FEE, --fee FEE     fee value
  -K KEY, --key KEY     private key of input address
  -N NEW_ADDRESS, --new-address NEW_ADDRESS
                        output address
  -C CHANGE, --change CHANGE
                        change address
```