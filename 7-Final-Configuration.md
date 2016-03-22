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

Verify that sudo is installed

```shell
apt-get install sudo
```

### Step 2: Set repository permissions

```shell
chown -R reposync:nginx /mnt/swus/Data/
chmod -R 755 /mnt/swus/Data/
```

### Step 3: Run repo_sync automatically

To run `repo_sync` once a day do:

```shell
ln -s /usr/local/src/swus/cron/reposync.cron.sh /etc/cron.daily/reposync
chmod +x /etc/cron.daily/reposync
```

Or to run `repo_sync` hourly:

```shell
ln -s /usr/local/src/swus/cron/reposync.cron.sh /etc/cron.hourly/reposync
chmod +x /etc/cron.hourly/reposync
```

### Step 4: Start Margarita

```shell
/etc/init.d/margarita restart
```

### Step 5: Start Nginx

```shell
/etc/init.d/nginx restart
```

### Closing

At this point your server is functioning and usable. Your SWUS server should be listening for `swus.domain.tld` and `margarita.domain.tld` on either http or https depending how you chose to configure nginx.

You can test reposado by using curl:

```shell
# Test Tiger
curl --user-agent "Darwin/8" <Your-SWUS-URL>/index.sucatalog
# Test Leopard
curl --user-agent "Darwin/9" <Your-SWUS-URL>/index.sucatalog
# Test Snow Leopard
curl --user-agent "Darwin/10" <Your-SWUS-URL>/index.sucatalog
# Test Lion
curl --user-agent "Darwin/11" <Your-SWUS-URL>/index.sucatalog
# Test Mountain Lion
curl --user-agent "Darwin/12" <Your-SWUS-URL>/index.sucatalog
# Test Mavericks
curl --user-agent "Darwin/13" <Your-SWUS-URL>/index.sucatalog
# Test Yosemite
curl --user-agent "Darwin/14" <Your-SWUS-URL>/index.sucatalog
# Test El Capitan
curl --user-agent "Darwin/15" <Your-SWUS-URL>/index.sucatalog
```

More information on testing [reposado](https://github.com/wdas/reposado/blob/master/docs/URL_rewrites.md#testing).

To configure an OS X client to use your server:

```shell
# for http:
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate http://swus.domain.tld/index.sucatalog
# or
sudo softwareupdate --set-catalog http://swus.domain.tld/index.sucatalog
```

Or for https:

```shell
# for https:
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate https://swus.domain.tld/index.sucatalog
# or
sudo softwareupdate --set-catalog https://swus.domain.tld/index.sucatalog
```

More information on configuring [reposado](https://github.com/wdas/reposado/blob/master/docs/client_configuration.md), just note that with this Nginx configuration url rewrites are enabled so you do not have to specify a different catalog for each version of OS X.

[Moving On: Extra Configuration](8-Extra-Configuration)