# terraform-github

Учебный проект декларативного управления ресурсами GitHub (репозиторий, защита ветки main, коллаборатор и webhook) средствами Terraform (провайдер integrations/github).

## Быстрый старт (новая инфраструктура)

1. Скопируйте шаблон переменных и заполните свои значения (имя нового репозитория должно быть свободно):

    cp terraform.tfvars.example terraform.tfvars

2. Задайте персональный токен GitHub (classic) через переменную окружения (не сохраняя в файлы):

    read -r -s -p 'GitHub token: ' GITHUB_TOKEN
    printf '\n'
    export GITHUB_TOKEN

3. Инициализируйте проект, проверьте и примените план:

    terraform init
    terraform fmt
    terraform validate
    terraform plan -out=lab.tfplan
    terraform show lab.tfplan
    terraform apply lab.tfplan

## Состояние (state)

Клонирование Git-репозитория не восстанавливает файл состояния terraform.tfstate. Для работы с уже существующей инфраструктурой необходим исходный файл состояния либо импорт существующих объектов (terraform import).
