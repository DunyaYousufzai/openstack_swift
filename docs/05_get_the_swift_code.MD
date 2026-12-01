### Task A · Step 11: Get the Swift code

**The idea:** We download Swift's source code from the internet (with `git`, like you use for your repo) and install it into the venv. There are two pieces:

- **python-swiftclient**: The `swift` command you'll use to upload and download files. This is the *customer side*.
- **swift**: The storage system itself (proxy, servers, replicators…). This is the *server side*.

**Example:** It's like installing both the Dropbox app (client) and Dropbox's data center software (server) on the same computer.

### Inside the VM

No `sudo` needed, because we install into the venv.

```bash
cd $HOME
```

Moves into your home directory.

```bash
git clone https://opendev.org/openstack/python-swiftclient.git
```

Downloads the client code into `~/python-swiftclient`.

```bash
cd $HOME/python-swiftclient && pip install -e . && cd $HOME
```

Installs the client.

`-e` means **"editable"**: Python uses the downloaded folder directly.

```bash
git clone https://github.com/openstack/swift.git
```

Downloads the Swift server code into `~/swift`.

```bash
cd $HOME/swift && pip install -r requirements.txt && pip install -e . && cd $HOME
```

Installs Swift's libraries (`requirements.txt`), then Swift itself.

```bash
cd $HOME/swift && pip install -r test-requirements.txt && cd $HOME
```

Installs the extra tools needed to run the tests (Task A · Step 17).

```bash
which swift swift-init
```

Checks that the two main commands exist.

**Time:** About 5–10 minutes, with lots of `Collecting… / Installing…` lines. That's normal.

### To undo

```bash
rm -rf ~/swift ~/python-swiftclient
```

Removes both downloaded repositories. Recreate the venv if needed.