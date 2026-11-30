# Node.js CI/CD to AWS EC2

Node.js-проєкт із пайплайном GitHub Actions: збірка та автоматичний деплой на AWS EC2 по SSH.

## Секрети GitHub Actions

- `EC2_HOST` — публічна IP-адреса EC2
- `EC2_USER` — користувач EC2 (наприклад, `ubuntu`)
- `EC2_SSH_KEY_B64` — приватний `.pem` ключ у форматі Base64 (в один рядок)

## Кроки пайплайну (`.github/workflows/ci.yml`)

1. Завантаження коду, встановлення Node.js, `npm install`, `npm run build` і збереження артефакту.
2. Розшифрування SSH-ключа (`EC2_SSH_KEY_B64` → `key.pem`).
3. Копіювання файлів збірки на EC2 через `scp`.
4. Запуск застосунку на EC2 через `ssh`.
