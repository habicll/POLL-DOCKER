# Poll 
FROM python:3.11.6-slim-bullseye
WORKDIR /poll
COPY requirements.txt .
RUN pip install --no-cache-dir -r /poll/requirements.txt
COPY . .
EXPOSE 80
CMD ["python","-u","app.py"]