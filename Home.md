# SWUS installation wiki

Throughout this guide I will go over the procedure that worked very well in my environment. In my environment I used Debian and Nginx. I've seen many `reposado` & `margarita` setups that use Apache, I wanted to achieve the same results but with a lighter web server. Finally I have not tested this on RHEL/CentOS, but it should work. That being said this guide is written for Debian. 

## First things first... Downloads.

We are going to download this project's files to `/usr/local/src`.

Do the following:

```shell
cd /usr/local/src
git clone --recursive https://github.com/MelonSmasher/swus.git
```




