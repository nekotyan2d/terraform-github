# terraform-github

Декларативное управление ресурсами GitHub (`github_repository`, `github_branch_protection`, `github_repository_collaborator`, `github_repository_webhook`) с помощью Terraform и провайдера `integrations/github`.

## Подготовка конфигурации

1. Скопируйте шаблон переменных и замените заглушки на реальные значения:

```bash
cp terraform.tfvars.example terraform.tfvars
```

В `terraform.tfvars` укажите:
- `github_owner` — ваш логин GitHub;
- `collaborator_login` — логин коллаборатора;
- `webhook_url` — HTTPS-адрес учебного endpoint (например, URL учебного HTTPS webhook-прокси).

2. Передайте персональный токен GitHub (с правом `public_repo`) через переменную окружения без сохранения в файлы:

```bash
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
```

## Запуск Terraform

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
terraform apply lab.tfplan
```

После проверки и применения плана удалите временный файл плана:

```bash
rm -f lab.tfplan
```

## Важные примечания

- Для развёртывания новой инфраструктуры имя репозитория (`devops-terraform-lab`) должно быть свободно в учётной записи владельца.
- Клонирование Git-репозитория **не восстанавливает состояние Terraform** (`terraform.tfstate` не хранится в Git). Для управления уже существующей инфраструктурой необходим исходный файл `terraform.tfstate` либо импорт существующих объектов (например, `terraform import github_repository.lab devops-terraform-lab`).
