## Start Swift and do a first upload

`swift-init main start` launches the core servers: the proxy (front door) plus the account, container, and object servers of all 4 nodes. Then we log in as the test user and upload a small file.


### Inside the VM

```bash
startmain
```
Starts the main servers.



```bash
sleep 5
```
Waits 5 seconds so everything has time to start.


```bash
ps aux | grep -c "[s]wift-"
```
Counts the running Swift processes. Expect roughly **15–20** for "main". The other ~50 come with `startrest` later.


```bash
curl -s -i -H 'X-Storage-User: test:tester' -H 'X-Storage-Pass: testing' http://127.0.0.1:8080/auth/v1.0 | head -8
```
Logs in as the test user through the Swift proxy. We should see `HTTP/1.1 200 OK` plus two important lines: **`X-Storage-Url`** and **`X-Auth-Token`**.


### First upload
The `swift` command handles the login for Us:

```bash
swift -A http://127.0.0.1:8080/auth/v1.0 -U test:tester -K testing stat
```
Shows account information, which proves that login works.


```bash
echo "hello Dunya" > /tmp/hello.txt
```
Creates a small test file.


```bash
swift -A http://127.0.0.1:8080/auth/v1.0 -U test:tester -K testing upload mycontainer /tmp/hello.txt
```
Uploads the test file into a container called `mycontainer`. A container is like a folder, and Swift creates it automatically if it doesn't already exist.


```bash
swift -A http://127.0.0.1:8080/auth/v1.0 -U test:tester -K testing list mycontainer
```
Lists what's inside `mycontainer`. We should see `tmp/hello.txt`.
