## Helper scripts and settings

**The idea:** Swift ships small scripts for the SAIO. The three we'll use most are `startmain` (start everything), `resetswift` (**wipe everything and start fresh**), and `remakerings` (build the "map"). We copy them to `~/bin` and add a few settings to `~/.bashrc` so every new terminal knows where things are.

**Example:** It's like putting the remote control on our desk and telling the TV which room it's in.

### Inside the VM

```bash
mkdir -p $HOME/bin
```
Creates `~/bin`, a folder where we'll keep the Swift helper scripts.



```bash
cd $HOME/swift/doc && cp saio/bin/* $HOME/bin && cd $HOME
```
Copies the SAIO helper scripts into `~/bin`.



```bash
chmod +x $HOME/bin/*
```
Makes all the helper scripts executable, so we can run them as commands.



```bash
sed -i "/find \/var\/log\/swift/d" $HOME/bin/resetswift
```
Removes one line from `resetswift` that deals with rsyslog logging.



```bash
cp $HOME/swift/test/sample.conf /etc/swift/test.conf
```
Copies the sample settings for the **tests** to `/etc/swift/test.conf`.



```bash
echo "export SWIFT_TEST_CONFIG_FILE=/etc/swift/test.conf" >> $HOME/.bashrc
```
Adds a setting to `~/.bashrc` that tells Swift where the test configuration file is.



```bash
echo 'export PATH=$PATH:$HOME/bin' >> $HOME/.bashrc
```
Adds `~/bin` to your `PATH`, so the helper scripts can be run as commands from any directory.



```bash
echo "export SAIO_BLOCK_DEVICE=/srv/swift-disk" >> $HOME/.bashrc
```
Tells Swift that the fake disk is `/srv/swift-disk`. This lets `resetswift` know which disk to reformat.



```bash
. $HOME/.bashrc
```
Reloads `.bashrc` so the new settings take effect in the current terminal.


```bash
ls $HOME/bin
```
Lists the helper scripts. We should see `remakerings`, `resetswift`, `startmain`, `startrest`, and a few more.


```bash
echo $SAIO_BLOCK_DEVICE $SWIFT_TEST_CONFIG_FILE
```
Prints the two settings we just configured. We should see:

```text
/srv/swift-disk /etc/swift/test.conf
```

⚠️ **Warning:** `resetswift` **deletes all data in Swift** by reformatting the fake disk. That's useful for starting clean, but  we should never run it in the middle of an experiment. The probe tests also call it automatically.

### To undo

```bash
rm -rf ~/bin /etc/swift/test.conf
```
Removes the helper scripts and test configuration.

Then we should remove the 3 `export` lines added to the end of `~/.bashrc`.