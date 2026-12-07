# Terraform для GitHub

Практическая работа №13. Конфигурация управляет учебным публичным репозиторием, правилом ветки main, коллаборатором и webhook. По итогам эксперимента webhook остаётся в конфигурации в отключённом состоянии.

Работайте в Linux или в домашнем каталоге WSL. Установите Terraform версии 1.6 или новее. Используется провайдер integrations/github 6.7.5.

```bash
umask 077
cp terraform.tfvars.example terraform.tfvars
```

Замените заглушки на логин владельца, логин согласившегося коллаборатора и HTTPS-адрес учебного webhook. Для нового развёртывания имя devops-terraform-lab должно быть свободно в аккаунте. Чтобы управлять существующими ресурсами, используйте исходный state или импортируйте уже созданные объекты. Клонирование этого репозитория не восстанавливает state.

В GitHub создайте краткосрочный персональный токен classic с областями public_repo и read:org. Право read:org необходимо для чтения защиты ветки через GraphQL у используемого провайдера. Введите его скрыто в текущем сеансе:

```bash
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
terraform init
terraform fmt -check
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

Проверьте владельца, имя репозитория и действия плана. Если все изменения ожидаемы, примените тот же сохранённый план:

```bash
terraform apply lab.tfplan
terraform plan -detailed-exitcode
rm -f lab.tfplan
unset GITHUB_TOKEN
```

Код 0 означает отсутствие запланированных изменений, 1 — ошибку, 2 — наличие изменений. Храните state и terraform.tfvars в закрытом каталоге. В Git публикуются HCL, lock-файл, README и пример переменных. После защиты удалите временные ресурсы по методичке и отзовите учебный токен.

