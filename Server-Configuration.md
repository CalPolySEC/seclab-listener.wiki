This configuration builds on the existing setup described in the [Website Server Configuration docs](https://github.com/WhiteHatCP/thewhitehat.club/wiki/Server-Configuration).

# nginx

```nginx
stream {
    server {
        listen 31337 ssl;

        ssl_certificate /etc/letsencrypt/live/thewhitehat.club/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/thewhitehat.club/privkey.pem;

        proxy_pass unix:/home/seclab/seclab.sock;
    }
}
```

# init script

``/etc/init.d/seclab``

```bash
#!/bin/sh
### BEGIN INIT INFO
# Provides:          seclab
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Description:       Seclab Bot Listener
### END INIT INFO

dir="/home/seclab"
cmd="./seclab <key>"
user="seclab"
group="nginx"

name=`basename $0`
pid_file="/var/run/$name.pid"
stdout_log="/var/log/$name.log"
stderr_log="/var/log/$name.err"

get_pid() {
    cat "$pid_file"
}

is_running() {
    [ -f "$pid_file" ] && ps `get_pid` > /dev/null 2>&1
}

case "$1" in
    start)
    if is_running; then
        echo "Already started"
    else
        echo "Starting $name"
        cd "$dir"
        if [ -z "$user" ]; then
            sudo $cmd >> "$stdout_log" 2>> "$stderr_log" &
        else
            sudo -u "$user" -g "$group" $cmd >> "$stdout_log" 2>> "$stderr_log" &
        fi
        echo $! > "$pid_file"
        if ! is_running; then
            echo "Unable to start, see $stdout_log and $stderr_log"
            exit 1
        fi
    fi
    ;;
    stop)
    if is_running; then
        echo -n "Stopping $name.."
        kill `get_pid`
        for i in {1..10}
        do
            if ! is_running; then
                break
            fi

            echo -n "."
            sleep 1
        done
        echo

        if is_running; then
            echo "Not stopped; may still be shutting down or shutdown may have failed"
            exit 1
        else
            echo "Stopped"
            if [ -f "$pid_file" ]; then
                rm "$pid_file"
            fi
        fi
    else
        echo "Not running"
    fi
    ;;
    restart)
    $0 stop
    if is_running; then
        echo "Unable to stop, will not attempt to start"
        exit 1
    fi
    $0 start
    ;;
    status)
    if is_running; then
        echo "Running"
    else
        echo "Stopped"
        exit 1
    fi
    ;;
    *)
    echo "Usage: $0 {start|stop|restart|status}"
    exit 1
    ;;
esac

exit 0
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
set -e
cd ..
PATH=/usr/lib/go-1.6/bin:$PATH
GIT_DIR=.git git checkout -f
sudo /etc/init.d/seclab stop
echo "Building..."
GOPATH=~/go go build -o /home/seclab/seclab github.com/WhiteHatCP/seclab-listener
sudo /etc/init.d/seclab start
```

We need to allow git to restart seclab. Using ``visudo``:

```
git ALL=NOPASSWD: /etc/init.d/seclab
```