FROM python:3.9-slim
WORKDIR /app
COPY requierments.txt requirement.txt
RUN pin install -r requirements.txt
COPY - -
CMD ["python","app.py"]