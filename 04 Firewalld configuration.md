## Firewalld status and enabling
```bash
#Firewalld state 
sudo systemctl status firewalld
sudo systemctl enable --now firewalld
sudo firewall-cmd --state

#Firewalld current conf
sudo firewall-cmd --list-all

#Firewalld zones
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-zones
```
![Photo](Assets/17.png)
## Changing zone
```bash
sudo firewall-cmd --zone=internal --change-interface=enp0s1
```
![Photo](Assets/18.png)


| Зона     | Уровень доверия | Назначение                                         |
| -------- | --------------- | -------------------------------------------------- |
| drop     | 0%              | Блокирует все входящие соединения                  |
| block    | 0%              | Блокирует входящие, разрешает исходящие            |
| public   | Низкий          | Публичные сети, разрешены только указанные сервисы |
| external | Низкий          | Внешняя сеть, обычно NAT и маскарадинг             |
| dmz      | Низкий          | Демилитаризованная зона                            |
| work     | Средний         | Рабочие сети                                       |
| home     | Средний         | Домашние сети                                      |
| internal | Средний         | Внутренние доверенные сети                         |
| trusted  | 100%            | Разрешает весь сетевой трафик                      |
## Setting services
```bash
# Убираем дефолтные cockpit и dhcp
sudo firewall-cmd --permanent --remove-service=cockpit
sudo firewall-cmd --permanent --remove-service=dhcpv6-client

# Ставим http
sudo firewall-cmd --permanent --add-service=http
```
![Photo](Assets/19.png)

- Без флага `--permanent` правило действует только в **runtime** (до перезагрузки).
- С флагом `--permanent` правило сохраняется на диск, но **не вступает в силу**, пока вы не перезагрузите конфигурацию. 
```bash
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
## Journaling denied packets
```bash
# It makes firewalld to log denied packets and then we can read them. It can be helpful in the future when you are investigating incidents
sudo firewall-cmd --set-log-denied=all
```

