---
title: 토큰빌 운영 기록
question: 혼자 운영하는 FastAPI 서비스에 헬스 체크와 SQLite 백업은 어떻게 붙이나
date: '2026-12-14'
topic: made
kind: operate
project: tokenbill
until_commit: 5af5230
summary: 배포 이후 첫 운영 점검에서 상태 확인 주소, CI 스모크 테스트, DB 백업 스크립트를 더하고 README 의 배포 절차를 실제 서버에 맞게 고쳤다.
materials: tokenbill 저장소의 README 와 git 기록
tags: [tokenbill, 운영, FastAPI, SQLite, Docker]
---

2026-12-03 하루에 토큰빌 저장소에 운영 관련 커밋 세 개를 넣었다. 상태 확인 주소 `/health` 를 두 앱에 만들었고, 이미지 빌드 전에 도는 스모크 테스트와 DB 백업 스크립트를 더했다. README 의 배포 절차는 실제 서버 구성과 달랐던 세 군데를 고쳤다. 사용량이나 오류 건수 같은 서비스 숫자는 저장소에 남아 있지 않아서 이 글에는 적지 않는다.

## 기간과 범위

지난 글(배포 기록, 2026-11-30) 이후부터 2026-12-03 까지다. 커밋은 세 개이고 모두 12-03 에 들어갔다. 첫 커밋이 파일 6개에 95줄을 더했고, 나머지 둘은 README 만 고쳤다.

## 상태 확인 주소

토큰빌 컨테이너 하나는 도메인 두 개를 받는다. 본 서비스와 AICV 포털이 Host 헤더로 갈린다. 지금까지 배포 후 확인은 첫 화면이 200 을 주는지 보는 것이었다. 첫 화면은 정적 HTML 이라 DB 가 죽어 있어도 200 이 나온다.

그래서 DB 에 `SELECT 1` 을 한 번 던지는 주소를 두 앱에 각각 만들었다.

```python
@app.get("/health", include_in_schema=False)
def health(db: Session = Depends(get_db)):
    """모니터링용. DB 에 닿는지만 본다."""
    from sqlalchemy import text
    db.execute(text("SELECT 1"))
    return {"ok": True}
```

DB 에 닿으면 `{"ok": true}` 를 준다. API 문서에는 보이지 않게 했다. 배포 후 확인 명령도 이 주소로 바꿨다.

```bash
curl -s http://localhost:8000/health
curl -s -H "Host: aicv.tokenbill.my" http://localhost:8000/health
```

## 빌드 전 스모크 테스트

GitHub Actions 는 `main` 에 푸시가 오면 곧바로 이미지를 만들어 올렸다. 앱이 뜨지 않는 코드도 이미지가 됐다. 이미지 빌드 앞에 한 단계를 넣었다.

```yaml
- name: Smoke test
  run: |
    pip install -q -r requirements.txt
    python docs/smoke.py
```

`docs/smoke.py` 는 임시 폴더에 SQLite 파일 두 개를 만들고 FastAPI 의 TestClient 로 앱을 띄운다. 두 도메인 각각에 대해 `/health` 가 200 과 `{"ok": true}` 를 주는지, 첫 화면이 200 인지 본다. 23줄이고 로컬에서도 같은 파일을 돌린다. 이 단계가 실패하면 이미지는 만들어지지 않는다.

## DB 백업

백업 스크립트 `docs/backup.sh` 를 새로 썼다. 쓰는 중인 SQLite 파일을 그대로 복사하면 깨진 사본이 나올 수 있어서, 컨테이너 안에서 sqlite3 의 backup API 로 사본을 뜬 뒤 꺼낸다.

```bash
docker exec "$NAME" python -c '
import glob, os, sqlite3
os.makedirs("/tmp/bk", exist_ok=True)
for src in glob.glob("/data/*.db"):
    dst = os.path.join("/tmp/bk", os.path.basename(src))
    if os.path.exists(dst):
        os.remove(dst)
    a = sqlite3.connect(src); b = sqlite3.connect(dst)
    a.backup(b); b.close(); a.close()
    print("backup", src)
'
```

꺼낸 사본은 날짜 이름으로 묶어 두고 14일이 지난 것을 지운다. cron 으로 하루 한 번 돌리는 것을 전제로 했다.

스크립트를 쓴 뒤 운영 서버를 확인해 보니, 이미 다른 백업 스크립트가 cron 으로 매일 돌면서 두 DB 를 날짜별로 복사하고 14일분을 남기고 있었다(2026-12-03 확인). 그래서 운영 서버에는 새 스크립트를 등록하지 않았다. README 에는 "운영 서버는 기존 것을 쓰고, 새 서버를 세울 때는 `docs/backup.sh` 를 쓴다" 고 적었다. 두 방식 모두 백업이 같은 서버에 남는다. 서버 자체가 사라지는 경우는 막지 못하고, 이 한계도 README 에 적어 두었다.

## README 를 실제 서버에 맞춘 것

README 의 배포 절차를 서버와 대조하면서 세 군데를 고쳤다.

첫째, 서버 주소를 README 에서 지웠다. 공개 저장소에 운영 서버의 주소가 적혀 있었다.

둘째, 컨테이너를 띄우는 명령이다. README 는 `-e SECRET_KEY=...` 하나만 넘기는 것으로 적혀 있었는데, 실제 서버는 환경변수 8개를 파일 하나에 두고 `--env-file` 로 넘긴다. README 대로 띄우면 구글 로그인과 AICV 설정이 빠진 채로 뜬다.

셋째, 되돌리기용 태그의 위치다. 두 번째 커밋에서 지금 도는 이미지에 `tokenbill:prev` 태그를 붙이는 줄을 넣었는데, `docker stop` 과 `docker rm` 뒤에 두었다. 컨테이너를 지운 뒤에는 `docker inspect tokenbill` 이 찾을 대상이 없다. 세 번째 커밋에서 그 줄을 멈추기 전으로 옮겼다.

```bash
docker tag $(docker inspect tokenbill --format '{{.Image}}') tokenbill:prev   # 되돌리기용 (멈추기 전에)
docker stop tokenbill && docker rm tokenbill
docker run -d --name tokenbill -p 8000:8000 -v tokenbill-data:/data \
  --env-file ~/.tokenbill.env --restart unless-stopped \
  <이미지 주소>:latest
```

## 다음에 볼 것

`/health` 는 만들었지만 이 주소를 주기적으로 부르는 것은 아직 없다. 지금은 배포 직후 사람이 curl 로 한 번 보는 용도다. 백업은 같은 서버 안에만 있다. 복원 절차는 README 에서 한 번 썼다가 지웠고, 실제 서버 기준으로 다시 적어야 한다. 다음 운영 글에서는 이 세 가지가 어떻게 됐는지와, 볼 수 있다면 실제 사용 숫자를 적는다.
