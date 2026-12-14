<p align="center">
  <a href="https://ru.hexlet.io">
    <img src="https://simpleicons.org" alt="Hexlet Logo" width="60" />
  </a>
</p>
<h3 align="center">For Hexlet</h3>

---

# Настройка учебного сервера Ubuntu с помощью Ansible

Репозиторий содержит Ansible-плейбуки для базовой конфигурации удалённого сервера Ubuntu: установки и запуска веб-сервера Nginx, а также управления пакетом Git.

## Состав проекта

* `inventory.ini` — файл инвентаризации с параметрами подключения к целевому серверу.
* `playbook.yml` — установка Nginx, запуск службы и добавление её в автозагрузку.
* `install-git.yml` — установка пакета Git.
* `remove-git.yml` — удаление пакета Git.

## Запуск плейбуков

Перед запуском укажите актуальный IP-адрес сервера и имя пользователя в файле `inventory.ini`. При использовании парольного `sudo` добавляйте флаг `-K`.

**1. Установка и запуск Nginx:**
```bash
ansible-playbook -i inventory.ini playbook.yml -K
```

**2. Установка Git:**
```bash
ansible-playbook -i inventory.ini install-git.yml -K
```

**3. Удаление Git:**
```bash
ansible-playbook -i inventory.ini remove-git.yml -K
```
