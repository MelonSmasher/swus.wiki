# Setting up margarita

### Step 1: Easy_Install

Acquire easy_install from apt.

```shell
apt-get install python-setuptools
```

### Step 2: Simple JSON for python < 2.6

If the version of python that you are using is lower than version 2.6 you need to install simplejson.

```shell
easy_install simplejson
```

### Step 3: Install flask

```shell
easy_install flask
```

### Step 4: Link reposado

Link the reposado library.

```shell
ln -s /usr/local/src/swus/reposado/code/reposadolib /usr/local/src/swus/margarita/reposadolib
```

Link your reposado preferences.

```shell
ln -s /usr/local/sbin/preferences.plist /usr/local/src/swus/margarita/preferences.plist
```

### Step 5: Link Margarita init script

After this step do not bother starting the service, if your `repo_sync` command has not finished downloading updates and catalogs. 

For Debian:

```shell
ln -s /usr/local/src/swus/initd/debian/margarita /etc/init.d/margarita
update-rc.d margarita defaults
chkconfig --level 345 margarita on
```

For RHEL/CentOS:

**Note: I am not familiar with RHEL/CentOS this part of the directions needs work.**

```shell
ln -s /usr/local/src/swus/initd/rhel/margarita /etc/init.d/margarita
chkconfig --level 345 margarita on
```

[Moving On: Final Configuration](7-Final-Configuration)