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

### 17a: Unit tests

```bash
mkdir -p $HOME/logs
```

Creates a `logs` folder where we'll save the test results.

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