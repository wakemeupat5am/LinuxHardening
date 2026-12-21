## Hardening /tmp and /dev/shm
```bash
sudo vi /etc/fstab
```
![Photo](Assets/20.png)

```bash
# Reload daemons
sudo systemctl daemon-reload

# Mount /tmp if not mounted and remount /dev/shm, remount /tmp if it was mounted before
sudo mount /tmp
sudo mount -o remount /dev/shm

# Check if our settings are set
mount | grep /tmp
mount | grep /dev/shm
```
## Finding dangerous files and programs
```bash
# Программы которые при запуске работают от имени владельца
sudo find / -xdev -perm -4000
# Файлы доступные на запись всем
sudo find / -xdev -type f -perm -0002
# Файлы без владельцев
sudo find / -xdev -nouser
```
![Photo](Assets/21.png)

```bash
# gshadow и shadow должны быть максимально закрытыми
# passwd и group доступны для чтения всем
ls -l /etc/passwd /etc/shadow /etc/group /etc/gshadow

# если такими они не являются то делаем так:
chmod 644 /etc/passwd /etc/group
chmod 000 /etc/shadow /etc/gshadow
```
## Freezing /etc/passwd, /etc/shadow and /etc/group
```bash
lsattr /etc/passwd /etc/shadow /etc/group
chattr +i /etc/passwd /etc/shadow /etc/group

# Теперь никто не может добавлять пользователя
```
![Photo](Assets/22.png)

## Disabling logs deletion
```bash
# +Append only
sudo chattr +a /var/log/messages
# Но в принципе логи уже хранятся на SIEM и это может мешать ротации логов
```
