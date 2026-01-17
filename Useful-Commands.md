## Ubuntu

### Check who's trying to connect to ssh
`sudo grep "Failed" /var/log/auth.log | tail -20`

> [!NOTE]
> Block access to port 22, or disable root login

### Unban self from fail2ban
`sudo fail2ban-client set sshd unbanip YOUR_IP`

### Check who's listening on ports
`sudo ss -tlnp`

### Docker on Ubuntu

> [!IMPORTANT]
> Bind to localhost when mapping ports, eg: `127.0.0.1:8080:80`
> 
> Prevents docker skipping firewall rules and opening ports to public.

#### Check Docker's iptables chain
`sudo iptables -t nat -L DOCKER -n`


## Github

### Signing

#### Confirm commits are signed
`git log --show-signature -1`

#### Tell git to sign commits (SSH)
```bash
git config --global gpg.format ssh
git config --global user.signingkey <path-to-private-key>
git config --global commit.gpgsign true
```
> [!NOTE]
> replace with path to private ssh key (eg: windows -> ~/.ssh/id_ed25519)

#### Tell git to sign commits (GPG)

Win11: Install and configure [Gpg4Win](https://www.gpg4win.org/)

```bash
git config --global gpg.format openpgp
git config --global gpg.program "C:/Program Files (x86)/GnuPG/bin/gpg.exe"
git config --global commit.gpgsign true
```

#### List GPG keys
`gpg --list-keys --keyid-format=long`

#### Export GPG key
`gpg --armor --export YOUR_KEY_ID`

> [!NOTE]
> KEY_ID is the value after `rsa../`

#### Verify git config

```bash
# verify 
git config --global --get gpg.format
git config --global --get user.signingkey
```