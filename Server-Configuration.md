This configuration builds on the existing setup described in the [Website Server Configuration docs](https://github.com/WhiteHatCP/thewhitehat.club/wiki/Server-Configuration).

# nginx

```nginx
stream {
    server {
        listen 1234 ssl;
        ssl_protocols TLSv1.2;
        proxy_pass localhost:1235;
    }
}
```

# systemd

todo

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
# todo
```