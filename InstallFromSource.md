# Install from source

## Install Python 3.7+

```
$ sudo apt install python3
```

## Install Silicoin in virtual environment

```
$ python3.8 -mvenv venv
$ source venv/bin/activate
$ pip install --upgrade pip
$ pip install -i https://hosted.chia.net/simple/ miniupnpc==2.1 setproctitle==1.1.10
$ pip install git+https://github.com/silicoin-network/silicoin-blockchain.git@b256924d0dd250fd34480c70dc4dcaaa0d82e9e2
```

## Run Silicoin

```
$ chia init
$ chia plots add /path/to/plots
$ chia start farmer
```

