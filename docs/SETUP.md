# gpt.project-ms.kr (Open WebUI) 배포 가이드

`project-ms.kr` VPS 위에 **Open WebUI 공식 이미지**를 올리고, **Watchtower**로 매일 04:00 KST 자동 업데이트하는 구성입니다.

- 서브도메인: `gpt.project-ms.kr`
- 포트: **3001** (외부) → 8080 (OpenWebUI 내부)
- 이미지: `ghcr.io/open-webui/open-webui:main` (rolling latest)
- 배포 디렉토리: `/opt/gpt/`
- 데이터 영속화: docker named volume `gpt_open-webui` → `/app/backend/data`

---

## 1. 사전 준비

### 1-1. DNS A 레코드
도메인 등록기관(또는 Cloudflare)에서 `gpt` → VPS IP **A 레코드** 추가. TTL 5분.

### 1-2. 포트 레지스트리 업데이트
`PLATFORM_BRIEFING.md` §2 표 반영:

| 포트 | 프로젝트 | 서브도메인 | 상태 |
|------|---------|-----------|------|
| 3001 | open-webui | gpt.project-ms.kr | 운영 중 |

### 1-3. 시크릿 생성
```bash
openssl rand -hex 32
```
출력값을 `.env.production` 의 `WEBUI_SECRET_KEY` 로 사용.

---

## 2. VPS 배포 (처음 한 번)

```bash
# deploy 유저로 SSH 접속 후

# (1) 디렉토리
sudo mkdir -p /opt/gpt
sudo chown deploy:deploy /opt/gpt
cd /opt/gpt

# (2) docker-compose.yml, .env.production 업로드
#     - docker-compose.yml 은 레포의 것 그대로
#     - .env.production 은 레포의 .env.example 를 기반으로 실값 채워서 생성
chmod 600 .env.production

# (3) nginx 설정 (HTTP 먼저)
sudo cp /path/to/nginx/gpt.conf /etc/nginx/sites-available/gpt.conf
sudo ln -s /etc/nginx/sites-available/gpt.conf /etc/nginx/sites-enabled/gpt.conf
# 443 server 블록은 cert 가 없으면 nginx -t 실패하므로, 최초 1회만
# 443 블록을 주석 처리하고 80 블록만 활성화 → certbot 발급 → 주석 해제 → reload
sudo nginx -t
sudo systemctl reload nginx

# (4) TLS 발급
sudo certbot --nginx -d gpt.project-ms.kr
# (또는 webroot 방식: sudo certbot certonly --webroot -w /var/www/certbot -d gpt.project-ms.kr)

# (5) 443 블록 주석 해제 후
sudo nginx -t && sudo systemctl reload nginx

# (6) 컨테이너 기동
docker compose pull
docker compose up -d

# (7) 헬스체크
docker compose ps                            # open-webui 가 healthy 로 표시될 때까지 ~1분
curl -I https://gpt.project-ms.kr            # 200
```

### 첫 접속
- `https://gpt.project-ms.kr` 접속
- 최초 가입 계정이 자동으로 **관리자**가 됩니다. 본인 계정 가입 후:
  - `.env.production` 에서 `ENABLE_SIGNUP=false` 유지 확인
  - `docker compose up -d` 로 재적용 (env 변경 시 재기동 필요)

---

## 3. 자동 업데이트 (Watchtower)

이미 `docker-compose.yml` 에 포함되어 있어 **별도 설정 불필요**합니다.

- 스케줄: 매일 04:00 KST (`WATCHTOWER_SCHEDULE=0 0 4 * * *`)
- 대상: `com.centurylinklabs.watchtower.enable=true` 라벨 붙은 컨테이너만 (= open-webui 만)
- 구 이미지 정리: 자동 (`WATCHTOWER_CLEANUP=true`)
- 데이터 볼륨은 유지 → 대화기록/사용자 DB 보존

### 수동 업데이트 (즉시)
```bash
cd /opt/gpt
docker compose pull
docker compose up -d
```

### 로그 확인
```bash
docker logs watchtower --tail 100
docker logs open-webui --tail 100
```

### 자동 업데이트를 "알림만"으로 전환하고 싶을 때
`docker-compose.yml` 의 watchtower environment 에 추가:
```yaml
WATCHTOWER_MONITOR_ONLY: "true"
```
이 경우 pull·재기동 없이 로그에 "new image available" 만 남김. 수동 업데이트는 위 커맨드로 실행.

---

## 4. 트러블슈팅

### `curl https://gpt.project-ms.kr` 이 502
- `docker compose ps` 로 healthy 인지
- `docker logs open-webui` 로 기동 로그 확인
- nginx `proxy_pass` 포트(3001)와 compose 바인딩(`127.0.0.1:3001:8080`) 일치 확인

### 스트리밍 응답이 중간에 끊김
- nginx `proxy_read_timeout`, `proxy_send_timeout` 가 3600s 인지 확인
- `proxy_buffering off` 누락 시 SSE 가 버퍼링되어 첫 토큰이 수십 초 지연

### 업데이트 후 기동 실패
```bash
# 직전 이미지 태그 확인
docker image ls ghcr.io/open-webui/open-webui
# 특정 digest 로 고정하려면 docker-compose.yml 의 image 를
#   ghcr.io/open-webui/open-webui@sha256:<digest>
# 로 바꿔 임시 롤백
```

### 데이터 백업
```bash
# volume 덤프
docker run --rm -v gpt_open-webui:/data -v $PWD:/backup alpine \
  tar czf /backup/open-webui-$(date +%F).tar.gz -C /data .
```

---

## 5. 파일 맵

| 레포 경로 | VPS 경로 | 동기화 방법 |
|---|---|---|
| `docker-compose.yml` | `/opt/gpt/docker-compose.yml` | 수동 `scp` (변경 시) |
| `.env.example` | — | 레포에만 |
| — | `/opt/gpt/.env.production` | VPS 에만 생성 (chmod 600) |
| `nginx/gpt.conf` | `/etc/nginx/sites-available/gpt.conf` | 수동 `scp` + symlink |

> 이 프로젝트는 CI/CD 가 없습니다. 공식 이미지 자동 업데이트는 Watchtower 가, 설정 변경은 수동 sync 가 담당합니다.
