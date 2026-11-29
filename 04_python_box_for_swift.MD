## Create a Python "box" for Swift

### The issue

Swift is a Python program.

Ubuntu 24.04 blocks installing Python packages system-wide with `sudo pip install`, because that could break Ubuntu's own tools.

The official guide still uses `sudo pip`, which would fail here with an error called `externally-managed-environment`.

### The solution

A **virtual environment (venv)**. It's a private folder where Swift and its Python libraries live, separate from Ubuntu's.

### Inside the VM

#### 1. Install the tool for creating venvs

```bash
sudo apt-get install -y python3-venv
```


#### 2. Create the venv

```bash
python3 -m venv --system-site-packages $HOME/.venv
```

Creates the venv in `~/.venv`.

`--system-site-packages` lets it reuse the Python libraries we already installed with `apt`.

#### 3. Make every new terminal use the venv automatically

```bash
echo ". $HOME/.venv/bin/activate" >> $HOME/.bashrc
```

Adds the venv activation command to `.bashrc`, so every new terminal automatically uses this venv.

#### 4. Turn it on right now

```bash
. $HOME/.venv/bin/activate
```



#### 5. Check which Python and pip are being used

```bash
which python3 pip
```

Both should point into:
/home/ubuntu/.venv/...


### To undo

Remove the virtual environment:

```bash
rm -rf ~/.venv
```


```bash
. $HOME/.venv/bin/activate
```