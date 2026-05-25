Модифицированная версия официального haproxy_exporter, которая поддерживает мониторинг нескольких HAProxy инстансов из одного экземпляра экспортера.

## Возможности

- ✅ Мониторинг нескольких HAProxy инстансов одновременно
- ✅ Поддержка Unix socket, TCP и HTTP протоколов
- ✅ Все метрики содержат лейбл `haproxy_instance` для идентификации источника
- ✅ Полная совместимость с официальным экспортером (один инстанс тоже работает)
- ✅ Устойчивость к ошибкам CSV парсинга
- ✅ Компактный Docker образ (~15MB)

## Быстрый старт

### 1. Скачайте бинарный файл

```bash
# Linux amd64
wget https://github.com/YOUR_USERNAME/haproxy-multi-exporter/releases/latest/download/haproxy_exporter-linux-amd64
chmod +x haproxy_exporter-linux-amd64
sudo mv haproxy_exporter-linux-amd64 /usr/local/bin/haproxy_exporter
```
### 2. Создайте конфигурационный файл
#### targets.yml
```
targets:
  - name: production
    uri: unix:/var/run/haproxy.sock
  - name: staging
    uri: unix:/var/run/haproxy-staging.sock
```
### 3. Запустите экспортер
bash
./haproxy_exporter --haproxy.targets=targets.yml --web.listen-address=:9101

