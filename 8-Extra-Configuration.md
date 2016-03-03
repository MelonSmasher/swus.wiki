# Extra Configuration

### Enable authentication on Margarita

Install `apache2-utils` so we can use `htpasswd`.

```shell
apt-get install apache2-utils
```

Make a directory to store the authentication file.

```shell
mkdir /etc/nginx/conf
```

Create the http authentication account, I'm using `admin` in the example. You can use whatever username you want.

```shell
htpasswd -c /etc/nginx/conf/htpasswd admin
# Follow the prompts
# New password:
# Re-type new password:
```

Edit your nginx config for margarita to use the authentication file.

```shell
vi /etc/nginx/conf.d/margarita.conf
```

Then uncomment the `auth_basic` and `auth_basic_user_file` directives.

Reload your Nginx configuration.

```shell
/etc/init.d/nginx reload
```


### Nginx v1.9.x only, enable HTTP 2.0 protocol (HTTPS configurations only)

```shell
vi /etc/nginx/conf.d/margarita.conf
vi /etc/nginx/conf.d/reposado.conf
```

For both files under the `HTTPS Configuration`, look for the `listen` directives. Comment out the active one, and then uncomment the one below it that looks like: `listen 443 ssl http2;`.

Reload your Nginx configuration.

```shell
/etc/init.d/nginx reload
```

### Nginx v1.8.x only, enable SPDY protocol (HTTPS configurations only)

Edit both the nginx configurations for `margarita` and `reposado`.

```shell
vi /etc/nginx/conf.d/margarita.conf
vi /etc/nginx/conf.d/reposado.conf
```

For both files under the `HTTPS Configuration`, look for the `listen` directives. Comment out the active one, and then uncomment the one below it that looks like: `listen 443 ssl spdy;`.

Reload your Nginx configuration.

```shell
/etc/init.d/nginx reload
```
