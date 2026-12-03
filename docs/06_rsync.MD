### Set up rsync

**rsync** is the program that copies files between the 4 fake nodes. When a copy goes missing, Swift's *replicator* uses rsync to send a fresh copy from a healthy node. We run rsync as a small **background service** that listens for these copy requests.
**rsync**: remote sync (or remote synchronization).

### Inside the VM

```bash
sudo cp $HOME/swift/doc/saio/rsyncd.conf /etc/
```
Copies Swift's ready-made rsync settings into `/etc`. They describe 12 "delivery points": account, container, and object for each of the 4 nodes.




```bash
sudo sed -i "s/<user-name>/${USER}/" /etc/rsyncd.conf
```


```bash
sudo systemctl enable rsync
```
Makes rsync start automatically on every boot.



```bash
sudo systemctl restart rsync
```
Starts rsync now.



```bash
rsync rsync://pub@localhost/
```
Asks rsync to list its delivery points.

### To undo

```bash
sudo systemctl disable --now rsync && sudo rm /etc/rsyncd.conf
```

Stops rsync, prevents it from starting automatically, and removes its configuration file.