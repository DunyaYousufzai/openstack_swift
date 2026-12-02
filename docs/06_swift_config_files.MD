## Swift config files

Each Swift program needs a settings file that tells it which address to listen on, which folder to store data in, which user to run as, and so on. Swift ships ready-made settings for SAIO. We copy them to `/etc/swift` and put in our username.

**What's inside (simplified):**

- `swift.conf`: global settings, including the **storage policies**: "gold" (3 copies, the default), "silver" (2 copies), and "ec42"
- `proxy-server.conf`: the "front door" on port **8080**, including test users like `test:tester` with password `testing`
- `account-server/1–4.conf`, `container-server/1–4.conf`, `object-server/1–4.conf`: one file per fake node. Node 1 listens on `127.0.0.1`, node 2 on `127.0.0.2`, and so on.

**Example:** It's like giving each of the 4 warehouses its own address card and rulebook.

### Inside the VM

```bash
sudo rm -rf /etc/swift
```
Removes any old `/etc/swift`. There is none yet, so it's just a safety step.



```bash
cd $HOME/swift/doc && sudo cp -r saio/swift /etc/swift && cd $HOME
```
Copies the SAIO settings folder to `/etc/swift`.



```bash
sudo chown -R ${USER}:${USER} /etc/swift
```
Makes `ubuntu` the owner of the Swift configuration files.



```bash
find /etc/swift/ -name \*.conf | xargs sudo sed -i "s/<user-name>/${USER}/"
```
Replaces the placeholder with your `<user-name>`



```bash
ls /etc/swift
```
Lists the Swift configuration files so we can check that they were copied.



```bash
grep -r "<user-name>" /etc/swift ; echo "placeholders left: $?"
```
Searches for leftover placeholders. It should find **none** and print `placeholders left: 1` (`1` means "nothing found").


```bash
systemctl is-active memcached
```
Checks that **memcached** (the login-token memory) is running. It should say `active`.



### To undo

```bash
sudo rm -rf /etc/swift
```
Removes the Swift configuration folder.
