# Подготовка

Скриншот с версией Terraform:

![98d3fec917714f82b658c804fc644a91.png](img/98d3fec917714f82b658c804fc644a91.png)

# Задание 1

Скриншот `terraform init`:

![c602c5a504df68d0661ab31b5e06c31a.png](img/c602c5a504df68d0661ab31b5e06c31a.png)



Согласно файлу .gitignore, допустимо сохранить личную, секретную информацию в файле personal.auto.tfvars



Скриншот `terraform apply`:

![f5b08e3418bab1f7ad489d3b5db1adfb.png](img/f5b08e3418bab1f7ad489d3b5db1adfb.png)

Ключ, в котором находится содержимое созданного ресурса в файле terraform.tfstate:  
`"result": "TJT8Hx37dnNdwE3w"`



В строке `resource "docker_image" {` не задано обязательное имя ресурса

В строке `resource "docker_container" "1nginx" {` имя ресурса начинается с цифры, а должно с буквы

В строке `name = "example_${random_password.random_string_FAKE.resulT}"` неверное имя аргумента `string_FAKE` и ошибка в слове `resulT`

Исправленный фрагмент кода:

```hcl
resource "docker_image" "nginx"{
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}"

  ports {
    internal = 80
    external = 9090
  }
}

```

Частичный вывод команды terraform apply:

![9026ad6b88b901f6938700cf4235d5cb.png](img/9026ad6b88b901f6938700cf4235d5cb.png)

Вывод команды docker ps:

![f4e0e9ddc4421028480032644e6d9f15.png](img/f4e0e9ddc4421028480032644e6d9f15.png)

`terraform apply -auto-approve`

Главная опасность ключа -auto-approve в команде terraform apply в том, что он полностью пропускает этап ручной проверки плана перед тем, как Terraform применит изменения, что повышает риск ошибки.  
Ключ может пригодиться, например, при использовании полностью автоматизированных CI/CD-пайплайнов. В таких системах изменения часто применяются без участия человека. Ключ -auto-approve позволяет пайплайну двигаться по этапам без остановок.

Вывод команды docker ps:

![78a0ff4fd2d292d254a3b60b53034109.png](img/78a0ff4fd2d292d254a3b60b53034109.png)

Частичный вывод команды `terraform destroy`:

![f98ff691704ef5c1c8594d834131b4de.png](img/f98ff691704ef5c1c8594d834131b4de.png)

Содержимое файла terraform.tfstate:

```hcl
{  
  "version": 4,  
  "terraform_version": "1.16.5",  
  "serial": 11,  
  "lineage": "4a0dd369-a772-b34a-6b8d-bf90d7c747b9",  
  "outputs": {},  
  "resources": [],  
  "check_results": null  
}
```

Все дело в атрибуте `keep_locally = true`  
Если он true, то образ Docker не будет удалён при уничтожении ресурсов Terraform.  
Цитата из документации:

> `keep_locally` (Boolean) If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.

