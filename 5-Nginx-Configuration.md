# Configure Nginx for reposado and margarita

We will configure Nginx to work with reposado including rewrites for different versions of OS X and margarita.

### Step 1: Nginx.conf

```shell
# remove default nginx.conf
rm /etc/nginx/nginx.conf
# copy our nginx.conf
cp /usr/local/src/swus/nginx/nginx.example /etc/nginx/nginx.conf
```

Edit `/etc/nginx/nginx.conf`, replace the `worker_processes` directive with the number of cores that your machine has.

```shell
vi /etc/nginx/nginx.conf
```

### Step 2: Create conf.d

```shell
mkdir /etc/nginx/conf.d
```

### Step 3: Install Nginx configs

If you have an ssl cert choose the ssl instructions, otherwise choose the plain text directions.

For SSL (HTTPS):

```shell
cp /usr/local/src/swus/nginx/conf.d/margarita-ssl.example /etc/nginx/conf.d/margarita.conf
cp /usr/local/src/swus/nginx/conf.d/reposado-ssl.example /etc/nginx/conf.d/reposado.conf
```

For Plain Text (HTTP):

```shell
cp /usr/local/src/swus/nginx/conf.d/margarita.example /etc/nginx/conf.d/margarita.conf
cp /usr/local/src/swus/nginx/conf.d/reposado.example /etc/nginx/conf.d/reposado.conf
```

### Step 4: Edit Nginx configs

Edit `/etc/nginx/conf.d/reposado.conf` and `/etc/nginx/conf.d/margarita.conf` read through the comments, directives that should be changed should be fairly obvious. 

Look for any directives that are set to `swus.domain.tld` & `margarita.domain.tld` and set them to your server's fqdn. **Make sure that the fqdn(server_name) for reposado is different than margarita!** 

If you choose to use ssl make sure to fill in the paths to your ssl key and ssl cert.

```shell
vi /etc/nginx/conf.d/reposado.conf
vi /etc/nginx/conf.d/margarita.conf
```

[Moving On: Margarita Setup](6-Margarita-Setup)