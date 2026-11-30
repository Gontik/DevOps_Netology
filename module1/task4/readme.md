# Задача 0

Установлена правильная версия docker compose:

![2d408c839ad0eb5a0e7758f45f96f92d.png](img/2d408c839ad0eb5a0e7758f45f96f92d.png)

&nbsp;

# Задача 1

- Ссылка на fork репозитория: https://github.com/Gontik/shvirtd-example-python/
- Создал файл Dockerfile.python https://github.com/Gontik/shvirtd-example-python/blob/main/Dockerfile.python
- Запустил сборку Docker:

![04bf696b7607bc0f423d57b74da5acee.png](img/04bf696b7607bc0f423d57b74da5acee.png)

- Создал сеть для тестирования работы программы, запускаю контейнер MySQL, затем, узнаю, какой IP адрес получил контейнер и запускаю контейнер с приложением:

![e3eb58d0574b27f42f59046776e44969.png](img/e3eb58d0574b27f42f59046776e44969.png)

- Отправил запрос curl в другом окне:

![0628f255d24cab36e6da1961919c89cc.png](img/0628f255d24cab36e6da1961919c89cc.png)

Видно, что приложение работает - выводит сообщение, что мы используем неверный порт 5000.

- Проверил логи контейнера приложения, видно, что всё в порядке:

![ac26f95a9020958178ebae35f1d8e8fc.png](img/ac26f95a9020958178ebae35f1d8e8fc.png)

## Пункт 3\*

- Запустил MySQL в Docker:

![bf8e7fc9c96840a700834a3cc2163336.png](img/bf8e7fc9c96840a700834a3cc2163336.png)

- Создал python среду venv:

![b39956bf226f8160844230c98ef09718.png](img/b39956bf226f8160844230c98ef09718.png)

![84d7d065dc3fd80ec72bdb76a47820da.png](img/84d7d065dc3fd80ec72bdb76a47820da.png)

![8a4ef6ef86ef13574e60b4c66103066b.png](img/8a4ef6ef86ef13574e60b4c66103066b.png)

- Настроил переменные окружения и запустил приложение:

![62a8935be43808eaac9395c54e964d32.png](img/62a8935be43808eaac9395c54e964d32.png)

- Отправил запрос curl в другом окне:

![f257d656a98efddd1bd5b35fd8061494.png](img/f257d656a98efddd1bd5b35fd8061494.png)

Видно, что приложение работает - выводит сообщение, что мы используем неверный порт 5000.

&nbsp;

## Пункт4\*

- Добавил в файл main.py https://github.com/Gontik/shvirtd-example-python/blob/main/main.py возможность изменять имя таблицы:

```python
table_name = os.environ.get('TABLE_NAME', 'requests')
```

- Использовал f" синтаксис для подстановки переменной table_name:

```python
print(f"Соединение с БД установлено и таблица {table_name} готова к работе.")
query = f"INSERT INTO {table_name} (request_date, request_ip) VALUES (%s, %s)"
query = f"SELECT id, request_date, request_ip FROM {table_name} ORDER BY id DESC LIMIT 50"

```

&nbsp;

# Задача 3

- Создал файл compose.yaml https://github.com/Gontik/shvirtd-example-python/blob/main/compose.yaml
- Запустил проект:

![81370f7cb2d85b002b015698f0bec123.png](img/81370f7cb2d85b002b015698f0bec123.png)

- Проверил работу:

![8173ad58aa175bab04232520e0dfd1cd.png](img/8173ad58aa175bab04232520e0dfd1cd.png)

- Выдержка из лога контейнера:

![8ab004c791b643c39cb75b0b3ba4f943.png](img/8ab004c791b643c39cb75b0b3ba4f943.png)

- Подключился к контейнеру базы данных и выполнил запросы:

![80e36c9d8ce044dd6c6f56c03717b001.png](img/80e36c9d8ce044dd6c6f56c03717b001.png)

![bf3830783f23e0ae2784bde072eb14da.png](img/bf3830783f23e0ae2784bde072eb14da.png)

&nbsp;

# Задача 4

Я изначально делал задание на ВМ в Yandex Cloud.

- Создал bash скрипт deploy.sh:

```bash
#!/bin/bash

REPO_URL="https://github.com/Gontik/shvirtd-example-python.git"
TARGET_DIR="/opt/shvirtd-example-python"

# Удаление каталога, если он существует
sudo rm -rf "${TARGET_DIR}"

# Клонирование репозитория
sudo git clone "$REPO_URL" "$TARGET_DIR"
cd "$TARGET_DIR"

echo "==== Запуск docker compose ===="
docker compose up -d --build

echo "==== Статус контейнеров ===="
docker ps -a
```

- Запустил скрипт:

![91f02098881187b05b6069e4b4312f80.png](img/91f02098881187b05b6069e4b4312f80.png)

![c37946294e4b671a6348761a16b43ffd.png](img/c37946294e4b671a6348761a16b43ffd.png)

- Проверил на сайте https://check-host.net/check-http:

![fa9578189a7f35aa0c35236c01e884d4.png](img/fa9578189a7f35aa0c35236c01e884d4.png)

- Выполнил повторный запрос к базе данных:

![1cd6c97527d8f9976d331dde582b4dfa.png](img/1cd6c97527d8f9976d331dde582b4dfa.png)

- Ссылка на fork репозитория: https://github.com/Gontik/shvirtd-example-python

&nbsp;

# Задача 6

- Скачал и docker образ hashicorp/terraform:latest и запустил dive:

![559a954f0ffe68ed613fa08f32519232.png](img/559a954f0ffe68ed613fa08f32519232.png)

- Нашел /bin/terraform:

![5481ac23f458acdf2d5da03f7e5250e1.png](img/5481ac23f458acdf2d5da03f7e5250e1.png)

- Сохранил образ через docker save и распаковал архив:

![163f1bd82d3d65dc59f59bbcfe4b43c5.png](img/163f1bd82d3d65dc59f59bbcfe4b43c5.png)

- Проверил, что файл находится в слое и распаковал его содержимое:

![2fcf48fcfddea108757062ad109b86b2.png](img/2fcf48fcfddea108757062ad109b86b2.png)

- Файл распакован:

![fff149ca8fa196b7fad8966bcecbe5eb.png](img/fff149ca8fa196b7fad8966bcecbe5eb.png)

&nbsp;
