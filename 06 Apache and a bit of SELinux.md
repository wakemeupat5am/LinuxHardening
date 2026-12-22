## SELinux Current settings
```bash
# Current state: enforcing | permissive | disabled
getenforce

# Disabled можно только в конфиге 
setenforce enforcing | permissive

# Configuration
vi /etc/sysconfig/selinux

# Проверить метки у объектов
ls -Z
```
![Photo](Assets/23.png)

## Installing Apache
```bash
# Для Apache нужен пользователь Apache и он сам её создает, но так как мы вчера отключали запись в /etc/passwd юзер не создастся
chattr -i /etc/passwd /etc/shadow /etc/group

# Установка
sudo dnf install httpd
sudo systemctl status httpd

# Если он не аквтиный
sudo systemctl start httpd
sudo systemctl enable httpd

chattr +i /etc/passwd /etc/shadow /etc/group
```
![Photo](Assets/24.png)

## Apache secure configuration
```bash
sudo dnf install mod_ssl -y

# Основная конфа
vi /etc/httpd/conf/httpd.conf
# Свой конф файл
vi /etc/httpd/conf.d/security.conf
```
![Photo](Assets/25.png)

| Настройка             | Описание                                       |
| --------------------- | ---------------------------------------------- |
| `ServerTokens Prod`   | Сокращает раскрытие информации о сервере       |
| `ServerSignature Off` | Убирает информацию о сервере со страниц ошибок |
| `TraceEnable Off`     | Отключает ненужный HTTP-метод TRACE            |
| `FileETag None`       | Отключает ETag, но может ухудшить кэширование  |
| `Timeout 60`          | Ограничивает ожидание операций ввода-вывода    |
| `KeepAlive On`        | Повторно использует TCP-соединения             |
| `KeepAliveTimeout 5`  | Ограничивает ожидание следующего запроса       |
```bash
# Настройки фаервола
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https

sudo firewall-cmd --reload
```
![Photo](Assets/26.png)

```bash
vi /etc/httpd/conf/httpd.conf

# <Directory /var/www/html>
#    Options -Indexes -Includes -ExecCGI
#    AllowOverride none
#    Require all denied
# </Directory>
```
- `Indexes` — запрещает автоматическое отображение содержимого директории.
- `Includes` — отключает Server Side Includes.
- `ExecCGI` — отключает выполнение CGI в этой директории.
- `AllowOverride None` — запрещает переопределение настроек через `.htaccess`.
## HTTP Headers
```bash
vi /etc/httpd/conf.d/headers.conf

# Header always set X-Content-Type-Options "nosniff"
# Header always set X-Frame-Options "SAMEORIGIN"
# Header always set Referrer-Policy "strict-origin-when-cross-origin"
# Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
```
- `nosniff` — предотвращает MIME sniffing.
- `SAMEORIGIN` — ограничивает встраивание сайта во фреймы чужих доменов.
- `Referrer-Policy` — ограничивает передачу Referer.
- `Permissions-Policy` — отключает ненужные браузерные возможности.

## Apache can only read, but can't write
```bash
# Владельцем /var/www/html становится root
sudo chown -R root:root /var/www/html

sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

## Self signed SSL
```bash
sudo mkdir -p /etc/httpd/ssl
sudo chmod 700 /etc/httpd/ssl

sudo vi /etc/httpd/ssl/openssl.cnf

sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:3072 \
-keyout /etc/httpd/ssl/apache.key \
-out /etc/httpd/ssl/apache.crt \
-config /etc/httpd/ssl/openssl.cnf
```
![Photo](Assets/27.png)

![Photo](Assets/28.png)

```bash
# Контрольная проверка сертификата
ls -l /etc/httpd/ssl

sudo apachectl configtest
sudo systemctl restart httpd
sudo systemctl status httpd
```
![Photo](Assets/29.png)

## Test index.html file
```bash
cd /var/www/html

vi index.html
# <p>It works!</p>
```
![Photo](Assets/30.png)
