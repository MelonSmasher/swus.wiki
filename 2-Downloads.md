# Time to download a few things...

We are going to download source files to `/usr/local/src`.

### Step 1: Get this project's source

```shell
cd /usr/local/src
git clone --recursive https://github.com/MelonSmasher/swus.git
```

### Step 2: Download Nginx's source

```shell
cd /usr/local/src
git clone https://github.com/nginx/nginx-releases.git nginx
```

### Step 3: Download Nginx initd script

```shell
cd /usr/local/src
git clone https://github.com/Fleshgrinder/nginx-sysvinit-script.git
```

[Moving On: Install Nginx](3-Install-Nginx)