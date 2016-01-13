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

[Moving On](Final-Configuration)