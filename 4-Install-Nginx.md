# Nginx installation from source

### Step 1: Build Prerequisites

```shell
apt-get install build-essential zlib1g-dev libpcre3 libpcre3-dev libssl-dev unzip chkconfig
```

### Step 2: Checkout to v1.8.0

```shell
# Move into nginx src directory.
cd /usr/local/src/nginx
# Checkout to the correct TAG, there might be later versions
git checkout v1.8.0
```

### Step 3: Configure

```shell
# Configure with the module path
./configure --user=nginx \
--group=nginx \
--prefix=/usr/share/nginx \
--sbin-path=/usr/sbin/nginx \
--conf-path=/etc/nginx/nginx.conf \
--pid-path=/var/run/nginx.pid \
--lock-path=/var/run/nginx.lock \
--error-log-path=/var/log/nginx/error.log \
--http-log-path=/var/log/nginx/access.log \
--without-http_scgi_module \
--without-http_uwsgi_module \
--with-http_gzip_static_module \
--with-pcre-jit \
--with-http_ssl_module \
--with-pcre \
--with-file-aio \
--with-http_realip_module \
--with-http_spdy_module
```

### Step 4: Compile and Install

```shell
# Compile nginx
make
# Install Nginx
make install
```

### Step 5: Finish Up

```shell
# Add the nginx user
useradd -r nginx
# Install NGINX init script
cd /usr/local/src/nginx-sysvinit-script
make
# Have chkconfig monitor nginx's config file
chkconfig --add nginx
chkconfig --level 345 nginx on
```

### Step 6: Test

```shell
nginx -v
service nginx start
service nginx status
```

[Moving On: Reposado Setup](5-Reposado-Setup)