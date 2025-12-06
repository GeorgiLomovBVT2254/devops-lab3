# Указать базовый образ Python
FROM python:3.11-slim

# Установить рабочую директорию внутри контейнера
WORKDIR /app

# Скопировать файл с зависимостями
COPY requirements.txt /app/

# Установить зависимости
RUN pip install --no-cache-dir -r requirements.txt

# Скопировать исходный код приложения
COPY src/ /app/src/

# Указать точку входа в приложение
CMD ["python", "/app/src/main.py"]
