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