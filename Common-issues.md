## GliNet Flint2

### Guest network "no internet"

```
/etc/init.d/dnscrypt-proxy restart
sleep 5
dig @127.0.0.1 -p 5453 google.com
```

> [!NOTE]
> `logread -e dnscrypt` to confirm its up

## Github

### Self-hosted runners

#### Cannot reconfigure expired runner

Delete `.runner*` files, run `./config.sh remove`, then continue with configuration process.

### mac: gh login invalid (in ssh session)

`security unlock-keychain ~/Library/Keychains/login.keychain-db`, type password, then run `gh auth status` to confirm you're logged in

> [!NOTE]
> it's possible ssh agent is also unavailable at this point, in that case (inside ssh session):
> - `eval "$(ssh-agent -s)"`
> - `ssh-add --apple-use-keychain ~/.ssh/id_ed25519   # or id_rsa, whichever you use`
> - verify with `ssh-add -l`