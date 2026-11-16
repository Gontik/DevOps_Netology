# Ответ на задачу 1

Ссылка на репозиторий:  
https://hub.docker.com/repository/docker/gontik/custom-nginx/general

&nbsp;

# Ответ на задачу 2

Скриншот консоли:

![222e8a613009c18533d91a8f60727d8a.png](img/222e8a613009c18533d91a8f60727d8a.png)

&nbsp;

# Ответ на задачу 3

Скриншоты консоли:

![f4524fd25ef2c15c8d2fade29840f567.png](img/f4524fd25ef2c15c8d2fade29840f567.png)![b79d98963bc5a64da979097cde88997b.png](img/b79d98963bc5a64da979097cde88997b.png)![eec909e10a00aadd55ccc64439149d96.png](img/eec909e10a00aadd55ccc64439149d96.png)![441d0ef761a58b7793829e6ea03758d8.png](img/441d0ef761a58b7793829e6ea03758d8.png)

&nbsp;

# Ответ на задачу 4

Скриншоты консоли:

![57a361b10c0d9223bca3e4c60d8b25a6.png](img/57a361b10c0d9223bca3e4c60d8b25a6.png)

![d699214673097f242abdaebd758994ce.png](img/d699214673097f242abdaebd758994ce.png)

&nbsp;

# Ответ на задачу 5

Cкриншоты консоли:

![ef13998ff0c88ebc26ca6c4896d3494f.png](img/ef13998ff0c88ebc26ca6c4896d3494f.png)

![0163a3faab2c41ff8ba9e32ddb076270.png](img/0163a3faab2c41ff8ba9e32ddb076270.png)

![aa39fa5da5b409e030343c17decc0f67.png](img/aa39fa5da5b409e030343c17decc0f67.png)

![ff629c74d4538e02f27371822b6df2b6.png](img/ff629c74d4538e02f27371822b6df2b6.png)

&nbsp;

Содержимое файла compose.yaml:

```yaml
version: "3"

include:
  - docker-compose.yaml

services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

```

&nbsp;

Cкриншот Portainer c задеплоенным компоузом:

![4cd670bfff8a9bad1723f50300d189cd.png](img/4cd670bfff8a9bad1723f50300d189cd.png)

&nbsp;