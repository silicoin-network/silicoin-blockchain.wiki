## Install Python 3.7+

```
$ sudo apt install python3 python3-venv
```

## Install Silicoin in virtual environment

```
$ python3 -mvenv venv
$ source venv/bin/activate
$ pip install --upgrade pip
$ pip install -i https://hosted.chia.net/simple/ miniupnpc==2.1 setproctitle==1.1.10
$ pip install git+https://github.com/silicoin-network/silicoin-blockchain.git
```

## Run Silicoin

```
$ chia init
$ chia plots add -d /path/to/plots
$ chia start farmer
```

