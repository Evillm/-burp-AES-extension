# Тестовый AES-сервер

Простой Flask-сервер для тестирования расширения AES Traffic Decryptor.

## Установка

```bash
pip install flask pycryptodomex
```

## Запуск

```bash
python3 server.py
```

Сервер запустится на `http://localhost:8888`

## Конфигурация для Burp

| Параметр | Значение |
|---|---|
| AES Key | `0123456789abcdef0123456789abcdef` |
| IV | `abcdef0123456789abcdef0123456789` |
| Target Host | `localhost` |

## Эндпоинты

| Метод | Путь | Описание |
|---|---|---|
| GET | /api/health | Проверка подключения (открытый текст) |
| POST | /api/login | Аутентификация (admin/secret123) |
| POST | /api/profile | Профиль с отражённым user_id |

## Быстрый тест

```bash
# Проверка подключения
curl http://localhost:8888/api/health

# Зашифрованный запрос через Burp Proxy
python3 -c "
from Cryptodome.Cipher import AES
from Cryptodome.Util.Padding import pad
import base64
key = bytes.fromhex('0123456789abcdef0123456789abcdef')
iv = bytes.fromhex('abcdef0123456789abcdef0123456789')
data = b'{\"username\":\"admin\",\"password\":\"secret123\"}'
cipher = AES.new(key, AES.MODE_CBC, iv)
print(base64.b64encode(cipher.encrypt(pad(data, 16))).decode())
"

# Отправить через Burp
curl -x http://127.0.0.1:8080 -X POST http://localhost:8888/api/login \
  -H "Content-Type: text/plain" -d "<ВСТАВЬТЕ_РЕЗУЛЬТАТ>"
```
