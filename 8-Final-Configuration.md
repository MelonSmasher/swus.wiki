# Final Configuration

These are the last steps.

**Note: Make sure that your `repo_sync` command has finished and all catalogs and updates have downloaded.**

To do this check your tmux session:

```shell
tmux attach -t repo_sync
```

Verify that the sync has finished, if not wait until it has finished before moving on.


### Step 1: Create a reposync user

```shell
useradd -M reposync
```

verify that sudo is installed

```shell
apt-get install sudo
```

### Step 2: Set repository permissions:

```shell
chown -R reposync:nginx /mnt/swus/Data/
chmod -R 755 /mnt/swus/Data/
```

