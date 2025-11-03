# Django Authentication System

Стандартная система аутентификации на Django с использованием встроенной модели пользователя.

## Возможности

- ✅ Регистрация новых пользователей (UserCreationForm)
- ✅ Авторизация пользователей
- ✅ Страница профиля (только для авторизованных пользователей)
- ✅ Автоматический редирект после регистрации на страницу входа
- ✅ Защита страницы профиля с помощью LoginRequiredMixin

## Установка

1. Создайте виртуальное окружение:
```bash
python -m venv venv
```

2. Активируйте виртуальное окружение:
```bash
# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```

4. Выполните миграции:
```bash
python manage.py migrate
```

5. Создайте суперпользователя (опционально):
```bash
python manage.py createsuperuser
```

6. Запустите сервер разработки:
```bash
python manage.py runserver
```

## Использование

После запуска сервера откройте браузер и перейдите по адресу:

- **Регистрация**: http://127.0.0.1:8000/accounts/register/
- **Вход**: http://127.0.0.1:8000/accounts/login/
- **Профиль**: http://127.0.0.1:8000/accounts/profile/ (требует авторизации)

## Структура проекта

```
projektDJ05/
├── config/              # Основные настройки проекта
│   ├── settings.py      # Настройки Django
│   ├── urls.py          # Главный файл URL маршрутизации
│   └── ...
├── accounts/            # Приложение для аутентификации
│   ├── views.py         # Представления (регистрация, профиль)
│   ├── urls.py          # URL маршруты приложения
│   └── ...
├── templates/           # HTML шаблоны
│   ├── base.html        # Базовый шаблон
│   └── accounts/
│       ├── register.html    # Страница регистрации
│       ├── login.html       # Страница входа
│       └── profile.html     # Страница профиля
├── manage.py
└── requirements.txt
```

## Настройки

В `config/settings.py` настроены следующие параметры:

- `LOGIN_URL = '/accounts/login/'` - URL для перенаправления неавторизованных пользователей
- `LOGIN_REDIRECT_URL = '/accounts/profile/'` - URL для перенаправления после успешного входа
- `LOGOUT_REDIRECT_URL = '/accounts/login/'` - URL для перенаправления после выхода

## Особенности реализации

- Используется стандартная модель пользователя Django (`django.contrib.auth.models.User`)
- Страница регистрации использует `UserCreationForm`
- Страница профиля защищена с помощью `LoginRequiredMixin`
- После успешной регистрации происходит автоматический редирект на страницу входа
- Современный и адаптивный дизайн интерфейса

