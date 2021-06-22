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
$ pip install git+https://github.com/silicoin-network/silicoin-blockchain.git@212d214b0fd3d9cda8f7d0fe92a5111249fe571d
```

## Run Silicoin

```
$ silicoin init
$ silicoin plots add -d /path/to/plots
$ silicoin start farmer
```

