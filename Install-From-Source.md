## Install Python 3.7+ 
```
$ sudo apt-get install python3 python3-venv
or
$ sudo yum install -y python3
```

## Install Silicoin
```
$ mkdir silicoin&cd silicoin
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/silicoin-network/silicoin-blockchain/main/install_scripts/installLinux.sh)"
```

## Run Silicoin
```
$ cd silicoin
$ . ./activate

$ silicoin init
$ silicoin plots add -d /path/to/plots
$ silicoin start farmer
...
```

## Install and Run Timelord
```
$ cd silicoin
$ . ./activate
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/silicoin-network/silicoin-blockchain/main/install_scripts/install-timelord.sh)"
$ silicoin start timelord
```

