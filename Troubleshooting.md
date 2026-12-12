# Troubleshooting

Problems seen on installed systems, with what you'll see, why it happens and what to do. The [short version](https://github.com/PaulTizzone/droptrace/blob/main/docs/troubleshooting.md) is in the repository. Edition-specific problems are in [Server](Server#troubleshooting), [Windows](Windows#troubleshooting) and [Viewer](Viewer).

## Docker: the container stops with "permission denied" on `/data`

**You see** the container stop a second or two after `docker compose up -d`. `docker ps -a` shows it as exited, and `docker logs droptrace` says:

```
droptrace: error: can't use LOG_DIR /data/default: mkdir /data/default: permission denied
```

(The profile name in the path is whichever profile the container runs: `default` unless `DT_PROFILE` says otherwise.)

**Why.** The container runs as its own root, with every capability dropped except `NET_RAW` and `NET_BIND_SERVICE` ([Docker: Settings and data](Docker#settings-and-data)). Without `CAP_DAC_OVERRIDE`, that root is treated like any other user for file permissions: it can write only to files and folders it owns, or that the permissions open to everyone. `./data` is mounted into the container as `/data`, so if your own user (say uid 1000, mode 755) owns it, the container can't make the profile's folder inside it.

**When it happens.** Only when the folder was made by someone other than root before the container first ran:

- you ran `mkdir data` (or `mkdir -p data/work`) as yourself before `docker compose up`. Docker's own bind-mount creation makes `./data` as root, so the [quick start](Docker#quick-start) never hits this;
- you made a new profile's `./data/<profile>/` folder as yourself ([Profiles](Docker#profiles));
- you unzipped a [Viewer export](Viewer#make-a-viewer-export) into `./data/<profile>/` as yourself. The same cause applies to the log files: the container can't append to files your user owns unless the permissions allow everyone to write. This case hasn't been tested.

**Fix.** Make the folder root's, then start the container again:

```bash
docker compose down
sudo chown -R root:root ./data
docker compose up -d
```

`docker compose up -d` should show it `healthy` in `docker ps` after about 30 seconds.

**Avoiding it:**

- Let Docker make `./data` on the first start (don't make it yourself). If you already made an empty one, `rmdir ./data` first.
- Make profile folders and bring files in with `sudo`: `sudo mkdir -p data/work`, `sudo cp -r export/logs/. data/work/`. They're root's from the start.
- Don't `chown` the folder to your own user to read the logs. Reading is fine as it is: root's files are readable by everyone unless you changed that. To copy a profile out, `sudo cp -r` it, or use the web page's exports.

**Why not just run the container as your user?** It would need `NET_RAW` and `NET_BIND_SERVICE` on the program itself, which Linux ignores while "no new privileges" is on (Compose sets it), or pings that can't trace routes, which would lose the verdicts. See [Known limitations](https://github.com/PaulTizzone/droptrace/blob/main/docs/known-limitations.md#docker-needs-host-networking-and-runs-as-root-inside). If you write your own Compose file and set `user:` to match the folder's owner, expect those limits.
