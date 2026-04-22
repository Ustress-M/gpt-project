# gpt-project — Open WebUI on project-ms.kr

`gpt.project-ms.kr` 에 Open WebUI 공식 이미지를 올리고 Watchtower 로 매일 자동 업데이트하는 운영 레포.

- 플랫폼 컨벤션: [PLATFORM_BRIEFING.md](PLATFORM_BRIEFING.md)
- 배포 가이드: [docs/SETUP.md](docs/SETUP.md)

## 구성

| 항목 | 값 |
|---|---|
| 서브도메인 | gpt.project-ms.kr |
| 포트 | 3001 → 8080 |
| 이미지 | `ghcr.io/open-webui/open-webui:main` |
| 자동 업데이트 | Watchtower, 매일 04:00 KST |
| 데이터 볼륨 | `gpt_open-webui` |

## 파일

- [docker-compose.yml](docker-compose.yml) — VPS `/opt/gpt/` 에 복사
- [.env.example](.env.example) — `.env.production` 생성용 템플릿
- [nginx/gpt.conf](nginx/gpt.conf) — `/etc/nginx/sites-available/gpt.conf`
