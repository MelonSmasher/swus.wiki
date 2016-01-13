# Reposado Setup

Time to setup and configure reposado.

### Step 1: Check Python

```shell
python --version
```

If your version is less than version `2.5`, you should update to a version `2.5`, `2.6`, or `2.7`.

### Step 2: Link Repo Utilities

```shell
cd /usr/local/src/swus/reposado
ln -s /usr/local/src/swus/reposado/code/repo_sync /usr/local/sbin/repo_sync
ln -s /usr/local/src/swus/reposado/code/repoutil /usr/local/sbin/repoutil
```

### Step 3: Configure repoutil

```shell
mkdir /mnt/swus/Data/html
mkdir /mnt/swus/Data/metadata
repoutil --configure
```

Answer the prompts:

```
Filesystem path to store replicated catalogs and updates []: /mnt/swus/Data/html
Filesystem path to store Reposado metadata []: /mnt/swus/Data/metadata
Base URL for your local Software Update Service []: <You-Server-HTTP-Address> # If you have ssl certs make sure to use https
```

### Step 4: Sync Repo

This next step can take many hours, so instead of running this in your current tty we will use tmux.

```shell
apt-get install tmux
```

Start a new tmux session.

```shell
tmux new -s repo_sync
```

Start the repo_sync program.

```shell
repo_sync
```

Detach from this tmux session and leave it running in the background by pressing `ctrl` + `b` then press `d`.

For more information on reposado, check out the [reposado wiki](https://github.com/wdas/reposado/wiki/Getting-Started-with-Reposado).

[Moving On: Nginx Configuration](5-Nginx-Configuration)