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

``/etc/system

```systemd
[Unit]
Description=Seclab Bot Listener
After=network.target

[Service]
User=seclab
Group=nginx
WorkingDirectory=/home/seclab
Environment="PATH=/usr/lib/go-1.6/bin/go"
ExecStart=/home/seclab/seclab

[Install]
WantedBy=multi-user.target
```

# Repo setup

Let's add the git user to the seclab user, and 

```bash
sudo usermod -a -G seclab git
```

And repo setup. You know the drill.

```bash
mkdir -p ~/go/src/github.com/WhiteHatCP/seclab-listener
cd ~/go/src/github.com/WhiteHatCP/seclab-listener
git init .
git config receive.denyCurrentBranch false
touch .git/hooks/post-receive && chmod 775 .git/hooks/post-receive
```

And the hook for ``.git/hooks/post-receive``:

```sh
#!/bin/sh
cd ..
PATH=/usr/lib/go-1.6/bin:$PATH
GIT_DIR=.git git checkout -f
GOPATH=~/go go build -o /home/seclab/seclab github.com/WhiteHatCP/seclab-listener
```