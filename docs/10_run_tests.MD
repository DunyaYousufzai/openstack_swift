## Run the tests

Swift has three kinds of tests. We run them one at a time, saving each output to a file (`tee`).

| Part | Test | What it checks | Time |
|---|---|---|---|
| **17a** | Unit tests | Small pieces of code, no servers needed
| **17b** | Functional tests | The whole system through the API
| **17c** | Probe tests | Failure scenarios: nodes down, files lost


### First, a shortcut (saves typing)

The `swift` command always needs the same 3 login details. We store them once:

```bash
echo "export ST_AUTH=http://127.0.0.1:8080/auth/v1.0" >> $HOME/.bashrc
echo "export ST_USER=test:tester" >> $HOME/.bashrc
echo "export ST_KEY=testing" >> $HOME/.bashrc
. $HOME/.bashrc
```

These commands save the authentication details in `~/.bashrc` and reload it so they are available in the current terminal.

```bash
swift list
```

After this, `swift list` alone works without specifying the login details each time.

---

### Unit tests

```bash
mkdir -p $HOME/logs
```

Creates a `logs` folder where we'll save the test results.


```bash
pip install --ignore-installed pytest
hash -r
which -a pytest
pytest --version
pytest --help | grep -c "cov-report"
```
install pytest
--ignore-installed makes pip install its own copy in the venv instead of saying "already satisfied" because of Ubuntu's copy. 
hash -r makes the terminal forget the old location of pytest

```bash
$HOME/swift/.unittests 2>&1 | tee $HOME/logs/17a-unittests.log | tail -20
```

Runs the unit tests.

- `2>&1` combines normal output and error output.
- `tee` saves the complete output to `$HOME/logs/17a-unittests.log` while also passing it along.
- `tail -20` shows only the last 20 lines on screen. Otherwise, we'd get thousands of lines.

The unit tests don't touch our running Swift services, so it's safe to leave Swift running.

At the end, we should see a summary like:

```text
X passed, Y skipped
```

---

### Functional tests

**What they do:** They talk to our running Swift through the real API (login, create containers, upload, download, delete, metadata, ACLs…). Swift must be running, and it is.

⚠️ They first **delete everything** in the test accounts, so `mycontainer` and `hello.txt` will vanish.

### Inside the VM

```bash
$HOME/swift/.functests 2>&1 | tee $HOME/logs/17b-functests.log | tail -20
```

Runs all the functional tests and saves the full output to a log file. The screen only shows the last 20 lines.


The full results are saved here:

```bash
tail -30 ~/logs/17b-functests.log
```
---

### Probe tests

**What they do:**  They deliberately cause failures: they stop nodes, delete files, and corrupt data, then check that Swift repairs itself through replication. 

⚠️ **Two warnings:**

- Each test calls `resetswift` first, which **wipes all Swift data**. That's fine because nothing important is in there yet.
- They need **all ~70 processes** running, not only the main ones. So we start the rest first.

### Inside the VM

```bash id="f8d3qa"
swift-init rest start
```
Starts the helper programs: replicators, auditors, updaters, reconstructors, expirers, and so on. This is the `startrest` step.

```bash id="6xq2pc"
sleep 10
```

Waits 10 seconds so the helper programs have time to start.

```bash id="a8w1rc"
ps aux | grep -c "[s]wift-"
```

Counts the running Swift processes.

### Run the probe tests

```bash id="m5h7vt"
$HOME/swift/.probetests 2>&1 | tee $HOME/logs/17c-probetests.log | tail -20
```
Runs the probe tests and saves the full output to `$HOME/logs/17c-probetests.log`.


The full results are saved here:
```bash id="n2k4vz"
tail -30 ~/logs/17c-probetests.log
```