FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
# TODO: Установите зависимости из requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
# TODO: Скопируйте файлы, нужные серверу во время работы, включая расписание
COPY . .

# TODO: Задайте команду запуска сервера так, чтобы он принимал соединения извне контейнера
CMD ["uvicorn", "server:create_app", "--factory", "--host", "0.0.0.0", "--port", "8000"]
