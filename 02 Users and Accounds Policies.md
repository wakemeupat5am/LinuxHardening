## Adding user Sysadmin
![[05.png]]
For sysadmin account I generated strong password using upper and lower cases, symbols and numbers. 
	Username: `sysadmin`
	Password: `B509Lxcn%X2q#7`
## Locking Root
![[06.png]]
```bash
# Just a command to lock root, so no one can login as root. We also will need to lock logning in as root in SSH
sudo passwd -l root
```

## Increasing password quality (pwquality)
```bash
sudo cat /etc/security/pwquality.conf
```
![[07.png]]
So these rules will apply for all passwords in our Linux machine. 
## Account lockout
![[08.png]]
```bash
sudo authselect select sssd with-faillock --force
sudo vi /etc/security/faillock.conf
# deny = 3          <- Блокировка после 3 попыток
# unlock_time = 900 <- Время блокировки
# even_deny_root
# root_unlock_time = 900
```
## Password aging
```bash
sudo chage -l sysadmin <- Дефолтные параметры
sudo chage -M 90 -m 7 -W 14 sysadmin
```
![[Pasted image 20261218195816.png]]
```bash
# Изменение правиль пароля системно для всех юзеров
sudo vi /etc/login.defs
# PASS_MAX_DAYS 90
# PASS_MIN_DAYS 7
# PASS_MIN_LEN 14
# PASS_WARN_AGE 7
```
## SU command restriction
```bash
sudo vi /etc/pam.d/su
#Убрать коммент на auth | required | pam_wheel.so use_uid
```
![[09.png]]
## Banners when loging in
```bash
sudo vi /etc/issue.net # <- SSH login banner
sudo vi /etc/issue     # <- Local console banner
sudo vi /etc/motd      # <- Message of the day

# CIS бенчмарки требуют таких баннеров
```

## Commands
```bash
# Поиск аккаунтов без пароля
sudo passwd -S -a | grep NP
```