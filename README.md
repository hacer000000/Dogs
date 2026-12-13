# DOGGO

DOGGO — сервис заказа выгула собак. Владелец создаёт заказ, выгульщик принимает его, проводит прогулку и отправляет фотоотчёт.

## Состав проекта

- `mobile/` — Flutter-приложение для iOS и Android.
- `backend/` — Django REST API.
- `docs/` — архитектура и описание MVP.

## Текущий статус

Начальный каркас проекта. Реальные платежи, SMS, GPS-трекинг и push-уведомления пока не подключены. Никакие демонстрационные функции не должны выдаваться за реальные.

## Технологии

- Flutter / Dart
- Python / Django
- Django REST Framework
- PostgreSQL (планируемая основная БД)
- Redis (для фоновых задач и временных данных на следующих этапах)

## Запуск backend

```bash
cd backend
python -m venv .venv
```

Windows:
```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Запуск мобильного приложения

Установите Flutter SDK, затем:

```bash
cd mobile
flutter pub get
flutter run
```

## Важно

Перед реальным запуском необходимо отдельно реализовать и проверить безопасность, обработку персональных данных, модерацию выгульщиков, платежи, фоновые разрешения геолокации и правила публикации в магазинах приложений.
