# Nginx로 getting-started-app 구동하기 (Windows)

이 앱은 Express 서버([src/index.js](src/index.js))가 정적 파일(`src/static`)과 `/items` API를
같은 포트(3000)에서 함께 제공합니다. Nginx는 80번 포트에서 요청을 받아 3000번 포트의 Node 앱으로
넘겨주는 **리버스 프록시** 역할을 합니다.

## 1) Nginx 다운로드 및 설치

```powershell
# 다운로드 (또는 https://nginx.org/en/download.html 에서 수동 다운로드)
Invoke-WebRequest -Uri "https://nginx.org/download/nginx-1.26.2.zip" -OutFile "$env:USERPROFILE\Downloads\nginx.zip"
##또는 현재 폴더에 다운로드
Invoke-WebRequest -Uri "https://nginx.org/download/nginx-1.26.2.zip" -OutFile ".\nginx.zip"

# 압축 해제 (예: C:\ 에 설치)
Expand-Archive -Path "$env:USERPROFILE\Downloads\nginx.zip" -DestinationPath "C:\" -Force
##또는 현재 폴더에 압축 해제
Expand-Archive -Path ".\nginx.zip" -DestinationPath ".\" -Force
```

압축을 풀면 `C:\nginx-1.26.2` 폴더가 생깁니다. 편의상 `C:\nginx` 로 이름을 바꿔도 됩니다.
만일 현재 폴더에 압축을 풀면, '.\nginx-1.26.2` 폴더가 생깁니다. 편의상 `.\nginx` 로 이름을 바꿔도 됩니다.

## 2) 설정 파일 수정

`...\nginx-1.26.2\conf\nginx.conf`를 열어 `http { ... }` 블록 안의 기본 `server { ... }` 블록을
아래 내용으로 교체합니다. (동일한 내용이 이 프로젝트의 [nginx.conf](nginx.conf)에도 있습니다.)

```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> 80번 포트가 이미 다른 프로그램(IIS, Skype 등)에 점유돼 있으면 `listen 80;`을
> `listen 8080;` 등으로 바꾸세요.

## 3) Node 앱 실행

```powershell
npm run dev
```

`localhost:3000`에서 Express가 정적 파일 + `/items` API를 서빙 중이어야 합니다.

## 4) Nginx 실행

```powershell
cd ...\nginx
.\nginx.exe
```

정상 실행되면 별도 출력 없이 백그라운드 프로세스로 뜹니다. 확인:

```powershell
Get-Process nginx
```

## 5) 브라우저 접속

`http://localhost` (80번 포트, 포트 번호 생략 가능)로 접속하면 Nginx가 요청을 받아
3000번 포트의 Node 앱으로 프록시합니다.

## 자주 쓰는 명령

```powershell
.\nginx.exe -s reload   # 설정 변경 후 재적용
.\nginx.exe -s stop     # 종료
.\nginx.exe -t          # 설정 파일 문법 검사
```
