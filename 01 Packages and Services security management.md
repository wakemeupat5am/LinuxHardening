## Deleting unnecessary packages
![Deleting unnecessary packages](Assets/01.png)

We are hardening web server, so it means we dont need packages like `tree and telnet`. Soon we also need to disable vsftpd and mask it: 
```bash
sudo dnf remove tree
sudo dnf remove telnet
```
## Disabling and masking FTP server
![Disabling and masking FTP server](Assets/02.png)

```bash
sudo systemctl disable vsftpd
sudo systemctl mask vsftpd
```
## Installing automatic updates
![Installing automatic updates](Assets/03.png)

```bash
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic-install.timer
```
From now this daemon will automatically install and update all of our packages between 06:00-07:00. But you can change update time here: `/usr/lib/systemd/system/dnf-automatic-install.timer`
## GPGkey Signed packages
![GPGkey Signed packages](Assets/04.png)

Then in the end we will ensure that we only install signed packages to prevent supply chain attack.
## Command lists
```bash
#Список пакетов
rpm -qa
rpm -qa | wc -l
sudo dnf remove package

#Подлинность пакетов
rpm -qa gpg-pubkey*
grep -r gpgcheck /etc/yum.repos.d

#Список активных сервисов
systemctl list-units --type=service --state=running

#Закрытие и остановление сервиса который не нужен
systemctl stop serviced
systemctl disable serviced
systemctl mask serviced

#Открытые порты
ss -tulnp

#DNF-automatic
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic-install.timer
```
