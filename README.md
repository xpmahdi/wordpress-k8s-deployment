# WordPress on Kubernetes (Minikube)
این مخزن شامل مانیفست‌های لازم برای دیپلوی وردپرس و MariaDB روی Kubernetes است.

## فایل‌ها
- namespace.yaml : ساخت Namespace `wordpress`
- secret.yaml : پسوردهای اولیه برای MariaDB
- mariadb.yaml : دیپلوی و سرویس دیتابیس
- wordpress.yaml : دیپلوی و سرویس وردپرس

## دیپلوی
```bash
kubectl apply -f namespace.yaml
kubectl apply -f secret.yaml
kubectl apply -f mariadb.yaml
kubectl apply -f wordpress.yaml
```
