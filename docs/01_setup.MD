
# What is Multipass?
It's a small program that creates and runs Ubuntu Linux virtual machines on our Mac. 


## brew install --cask multipass
## To undo: brew uninstall --cask multipass
What it does: downloads and installs the Multipass app.
What it does NOT do: create a VM or touch our files.


# Download  Ubuntu
## multipass launch 24.04 --name swift --cpus 4 --memory 8G --disk 60G
## To undo: multipass delete swift && multipass purge

What each part means:

24.04: Ubuntu 24.04 LTS, a stable Linux version that Swift supports
--name swift: what we call the VM
--cpus 4: uses 4 of my Mac's processor cores
--memory 8G: 8 GB RAM
--disk 60G: the VM's maximum disk size. It only uses space on my Mac as it fills up.

To ckeck: multipass list


## multipass shell swift
What it does: opens a terminal inside the Ubuntu VM. 
Our prompt will change to something like ubuntu@swift:~$. To leave, type exit


## sudo apt update && sudo apt upgrade -y
What it does: refreshes Ubuntu's list of software (update) and installs the latest fixes (upgrade). 
It's like running "Software Update" on a Mac, and it only affects the VM.

# Installing the tools Swift needs
sudo apt-get install -y curl gcc memcached rsync sqlite3 xfsprogs \
                     git-core libffi-dev python3-setuptools \
                     liberasurecode-dev libssl-dev

sudo apt-get install -y python3-coverage python3-dev python3-pytest \
                     python3-xattr python3-eventlet \
                     python3-greenlet python3-pastedeploy \
                     python3-pip python3-dnspython


memcached: a fast memory store that Swift uses to remember login tokens
rsync: copies files between the fake "servers". This is how replication happens in task b.
xfsprogs: tools for the XFS disk format that Swift stores data on
sqlite3: a tiny database where Swift keeps its lists of containers and objects
liberasurecode: math library for erasure coding, a possible feature for task c
gcc, libffi-dev, libssl-dev, python3-dev: build tools needed to compile parts of Swift
python3-…: libraries Swift is built on (Swift is written in Python), plus test tools

source : https://docs.openstack.org/swift/latest/development_saio.html

1. Leave the VM:
exit 

2. Restart the VM:
multipass restart swift

3. Go back in:
multipass shell swift

4. Quick check that the tools are installed:
memcached --version && rsync --version | head -1 && mkfs.xfs -V
