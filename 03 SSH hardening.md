## Creating NO-SHA1 crypto policy
```bash
sudo vi /etc/crypto-policies/policies/NO-SHA1.pmod 
```
![Photo](Assets/11.png)

This is how you make and apply crypto policies
```bash
sudo update-crypto-policies --set DEFAULT:NO-SHA1
```
## Creating and copying SSH keys to the Linux server
```bash
# On your local machine
ssh-keygen -t ed25519 -C "gabiden@mail.com"
```
![Photo](Assets/12.png)

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 sysadmin@127.0.0.1
```
![Photo](Assets/13.png)
![Photo](Assets/14.png)
## SSH secure configuration
![Photo](Assets/15.png)
```bash
sudo vi /etc/ssh/sshd_config.d/99-hardening.conf
```
![Photo](Assets/16.png)
```bash
sudo vi /etc/issue.net

# And then after you configured everything, time to restart SSH
systemctl restart sshd
systemctl status sshd
```
