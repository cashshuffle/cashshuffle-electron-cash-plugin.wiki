You can use bot if you want to use in scripts. 

## prerequirements

You need to install `schedule` module to use the bot. You can install it with pip:
```
pip install schedule
```

## Usage

```
usage: bot.py [-h] [--testnet] -P PORT -I STAT_PORT -S SERVER
              [-A {1000000.0,100000.0,1000.0}] [-F FEE] [-L LIMIT] -K KEY -N
              NEW_ADDRESS -C CHANGE [-T PERIOD]

CashShuffle bot

optional arguments:
  -h, --help            show this help message and exit
  --testnet             Use Testnet
  -P PORT, --port PORT  cashshuffle server port
  -I STAT_PORT, --stat-port STAT_PORT
                        cashshuffle statistics server port
  -S SERVER, --server SERVER
                        cashshuffle server port
  -A {1000000.0,100000.0,1000.0}, --amount {1000000.0,100000.0,1000.0}
                        amount to shuffle
  -F FEE, --fee FEE     fee value
  -L LIMIT, --limit LIMIT
                        minimal number of players to enter the pool
  -K KEY, --key KEY     private key of input address
  -N NEW_ADDRESS, --new-address NEW_ADDRESS
                        output address
  -C CHANGE, --change CHANGE
                        change address
  -T PERIOD, --period PERIOD
                        period for checking the server in minutes
```

Specify the CashShuffle server with `-S`, `-P` and `-I` parameters. Choose amount (with `-A` key) to shuffle and fee (with `-F`). Choose the limit (`-L` key) of members in pool to enter (if pool have less number of members then specified bot will stopped). Specify the privite key with `-K` parameter. Specify the new address and change with `-N` and `-C` parameter 