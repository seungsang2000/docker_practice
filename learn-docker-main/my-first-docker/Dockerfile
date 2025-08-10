# 이미지를 만들때 가장 먼저 만들어지는 베이스 이미지를 정의
FROM python:3.13-slim

# 도커 커맨드의 시작위치
WORKDIR /app

# 로컬의 코드를 복사해서 도커의 이미지안 /app 위치에 저장
COPY . /app

# 의존성 인스톨. 라이브러리 등
RUN pip install --no-cache-dir -r requirements.txt

# 포트 열기
EXPOSE 5000

# 최종적으로 커맨드 입력
CMD ["python", "app.py"]
