# Sudoku Solver
## Возможности
- Распознавание судоку с изображений через Google Gemini AI
- Решение головоломок методом обратного хода (backtracking)
- Авторизация и регистрация пользователей
- Личная история всех решений
- Административная панель для управления пользователями
- Адаптивный дизайн для всех устройств
- Drag-and-drop загрузка изображений

## Установка и запуск
### Требования
- Python 3.9 или выше
- API-ключ Google Gemini (получить в [Google AI Studio](https://ai.google.dev/))
- Git (опционально)

### 1 Клонирование репозитория
git clone <repository-url>
cd sudoku-solver


### 2 Создание виртуального окружения
# Linux / macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate

### 3 Установка зависимостей
pip install -r requirements.txt

### 4 Настройка переменных окружения
Создайте файл .env в корневой директории проекта:
FLASK_ENV=development
SECRET_KEY=your-secret-key-here
GEMINI_API_KEY=your-gemini-api-key-here

### 5 Инициализация базы данных
При первом запуске база данных создастся автоматически. Также будет создан администратор по умолчанию:
- Логин: admin
- Пароль: генерируется случайно и выводится в консоль при запуске

### 6 Запуск приложения 
python app.py
Приложение будет доступно по адресу: http://localhost:5000
