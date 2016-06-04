# nginx

We're assuming that nginx has been installed and configured according to the [Website deployment docs](#nginx).

We're going to use ``/etc/nginx/conf.d/thewhitehat.club.conf`` as our config path.

```nginx

```

# systemd

# Repo setup

You know the drill.

```bash
mkdir ~/seclab-listener
cd ~/seclab-listener
git init .
git config receive.denyCurrentBranch false
touch .git/hooks/post-receive && chmod 775 .git/hooks/post-receive
```

And the hook for ``.git/hooks/post-receive``:

```sh
#!/bin/sh
cd ..
GIT_DIR=.git git checkout -f
jekyll build --destination /var/www/thewhitehat.club/
find /var/www/thewhitehat.club/ -name "*.css" -o -name "*.html" | xargs zopfli -v --i1000 $1
```