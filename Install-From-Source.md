Install From Source

## Install Python 3.7+ 
```
$ sudo apt-get install python3 python3-venv
or
$ sudo yum install -y python3
```

## Install Silicoin
```
$ mkdir silicoin & cd silicoin
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/silicoin-network/silicoin-blockchain/main/install_scripts/installLinux.sh)"
```

## Run Silicoin
```
$ cd silicoin
$ . ./activate

$ sit init
$ sit plots add -d /path/to/plots
$ sit start farmer
...
```

## Install and Run Timelord
```
$ cd silicoin
$ . ./activate
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/silicoin-network/silicoin-blockchain/main/install_scripts/install-timelord.sh)"
$ sit start timelord
```
