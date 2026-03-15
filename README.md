# Домашнее задание к занятию «Система мониторинга Zabbix»

## Страхов Игорь Валерьевич

---

## Задание 1

### Установите Zabbix Server с веб-интерфейсом.

#### Процесс выполнения

**1. Установка PostgreSQL:**

```bash
sudo apt update
sudo apt install postgresql -y
```

**2. Добавление репозитория Zabbix (версия 6.0 LTS, Debian 11, PostgreSQL, Apache):**

```bash
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update
```

**3. Установка компонентов Zabbix Server, Frontend и Agent:**

```bash
sudo apt install zabbix-server-pgsql zabbix-frontend-php php7.4-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
```

**4. Создание базы данных и пользователя в PostgreSQL:**

```bash
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix
```

**5. Импорт начальной схемы и данных:**

```bash
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
```

**6. Настройка подключения к БД в конфиге Zabbix Server:**

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

В файле указать параметр:

```ini
DBPassword=<ваш_пароль>
```

**7. Запуск и включение в автозагрузку всех сервисов:**

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

**8. Вход в веб-интерфейс:**

Открыть в браузере `http://<IP-адрес-сервера>/zabbix`, выполнить первоначальную настройку через мастер установки и авторизоваться (логин по умолчанию: `Admin`, пароль: `zabbix`).

#### Результат

Скриншот авторизации в админке Zabbix:

![Авторизация в Zabbix](img/zabbix_hosts.png)

> На скриншоте видна главная страница Zabbix после авторизации — раздел Hosts с подключёнными хостами.

---

## Задание 2

### Установите Zabbix Agent на два хоста.

#### Процесс выполнения

**1. Установка Zabbix Agent на каждом хосте (Host-1 и strahov-igor-VirtualBox):**

```bash
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update
sudo apt install zabbix-agent -y
```

**2. Настройка конфигурации Zabbix Agent на каждом хосте:**

```bash
sudo nano /etc/zabbix/zabbix_agentd.conf
```

Параметры, которые нужно настроить:

```ini
Server=<IP-адрес-Zabbix-Server>
ServerActive=<IP-адрес-Zabbix-Server>
Hostname=<уникальное-имя-хоста>
```

Пример для Host-1 (IP Zabbix-сервера — 192.168.88.202):

```ini
Server=192.168.88.202
ServerActive=192.168.88.202
Hostname=Host-1
```

Пример для strahov-igor-VirtualBox:

```ini
Server=192.168.88.202
ServerActive=192.168.88.202
Hostname=strahov-igor-VirtualBox
```

**3. Перезапуск и включение агента в автозагрузку:**

```bash
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
```

**4. Проверка статуса агента:**

```bash
sudo systemctl status zabbix-agent
```

**5. Добавление агентов в Zabbix Server через веб-интерфейс:**

- Перейти в **Configuration → Hosts → Create host**
- Для каждого хоста указать:
  - **Host name** — как в параметре `Hostname` в конфиге агента
  - **Groups** — выбрать группу (например, `Linux servers`)
  - **Agent interfaces** — добавить интерфейс с IP-адресом хоста и портом `10050`

**6. Проверка данных:**

- Перейти в **Monitoring → Latest data**
- Выбрать хосты в фильтре и убедиться, что видны метрики (CPU, память, диск, сеть и т.д.)

#### Результат

**1. Скриншот раздела Configuration > Hosts (агенты подключены к серверу):**

![Hosts](img/zabbix_hosts.png)

> Видно три хоста: Host-1 (192.168.88.203:10050), Host-2 (192.168.88.202:10050) и Zabbix server (127.0.0.1:10050). У всех зелёный индикатор ZBX — агенты успешно подключены.

---

**2. Скриншот лога Zabbix Agent:**

![Лог Zabbix Agent](img/zabbix_agent_log.png)

> Команда `sudo tail -f /var/log/zabbix/zabbix_agentd.log` показывает, что агент успешно запущен: main process, listener'ы, active checks и collector работают корректно. TLS поддержка включена.

---

**3. Скриншот раздела Monitoring > Latest Data (данные с хостов):**

Данные с хостов Zabbix server и strahov-igor-VirtualBox (файловая система, сеть):

![Latest Data — storage и network](img/zabbix_latest_data_storage.png)

> Видны метрики: Free inodes, Space utilization, Total space, Used space для файловой системы `/`; Bits received/sent, Inbound packets для сетевого интерфейса enp0s3.

---

Данные с хоста Host-1 (CPU-метрики):

![Latest Data — CPU Host-1](img/zabbix_latest_data_cpu.png)

> Видны метрики процессора: Context switches per second, CPU idle/user/system/iowait time, CPU utilization, Interrupts per second, Load average (1m, 5m).

---

## Задание 3* (дополнительное)

> Задание со звёздочкой — не выполнялось.

---

## Использованные команды (сводка)

<details>
<summary>Все команды для Задания 1 (Установка Zabbix Server)</summary>

```bash
# Обновление пакетов и установка PostgreSQL
sudo apt update
sudo apt install postgresql -y

# Добавление репозитория Zabbix
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update

# Установка Zabbix Server, Frontend, Agent
sudo apt install zabbix-server-pgsql zabbix-frontend-php php7.4-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y

# Создание БД и пользователя
sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix

# Импорт схемы БД
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# Настройка пароля БД в конфиге
sudo sed -i 's/# DBPassword=/DBPassword=<ваш_пароль>/' /etc/zabbix/zabbix_server.conf

# Запуск сервисов
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

</details>

<details>
<summary>Все команды для Задания 2 (Установка Zabbix Agent)</summary>

```bash
# Добавление репозитория Zabbix (на каждом хосте)
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian11_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian11_all.deb
sudo apt update

# Установка агента
sudo apt install zabbix-agent -y

# Настройка конфига агента
sudo nano /etc/zabbix/zabbix_agentd.conf
# Server=<IP-Zabbix-Server>
# ServerActive=<IP-Zabbix-Server>
# Hostname=<уникальное-имя>

# Перезапуск и автозагрузка агента
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent

# Проверка статуса
sudo systemctl status zabbix-agent

# Просмотр лога агента
sudo tail -f /var/log/zabbix/zabbix_agentd.log
```

</details>
