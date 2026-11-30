---
title: '토큰빌은 어떻게 내보냈나: 서버는 이미지로, 로컬 도구는 npx 한 줄로'
question: 혼자 만든 서비스를 서버와 npm에 어떻게 배포하나요
date: '2026-11-30'
topic: made
kind: deploy
project: tokenbill
until_commit: c4462f7
summary: 토큰빌은 두 군데로 나가요. 웹 서비스는 main 에 푸시하면 GitHub Actions 가 컨테이너 이미지를 만들고 서버는 그 이미지를 받아 갈아 끼우기만 해요. 로컬 도구는 npm 패키지라서 처음 쓰는 사람은 명령 한 줄로 붙여요. 배포 명령과 첫 publish 에서 막힌 일을 적었어요.
materials: tokenbill 저장소의 README, 빌드 워크플로, git 기록
faq:
- {q: '서버에서 직접 빌드하면 안 되나요?', a: '할 수는 있지만 토큰빌은 하지 않아요. 빌드는 GitHub Actions 가 하고 서버는 만들어진 이미지를 받기만 해요. 서버가 작아도 되고, 커밋마다 이미지가 태그로 남아서 되돌리기도 쉬워요.'}
- {q: '배포할 때 데이터는 어떻게 지키나요?', a: DB 는 컨테이너 밖의 도커 볼륨에 있어서 컨테이너를 지우고 새로 띄워도 남아요. 스키마가 바뀌는 배포라면 갈아 끼우기 전에 볼륨 내용을 백업부터 해요.}
- {q: 'npm 패키지를 처음 올릴 때 주의할 점이 있나요?', a: 실행 파일 경로(bin)를 꼭 확인하세요. 토큰빌은 경로 앞의 ./ 때문에 npm 이 실행 파일을 빼 버려서 npx 로 실행되지 않았어요. 올리기 전에 npm pkg fix 를 한 번 돌리면 이런 걸 잡아 줘요.}
tags: [tokenbill, 배포, Docker, GitHub Actions, npm]
---

토큰빌은 두 군데로 나가요. 웹 서비스(리더보드, 사용량 대시보드)는 클라우드 서버 한 대에서 도커 컨테이너로 돌고, `main` 에 푸시하면 GitHub Actions 가 이미지를 만들어 올려 줘요. 서버에서는 그 이미지를 받아 컨테이너를 갈아 끼우기만 해요. 로컬 도구(업로더, 대화 뷰어, 작업 보드)는 npm 패키지라서, 처음 쓰는 사람은 AI 도구에 명령 한 줄로 붙이면 끝이에요.

## 웹 서비스: 빌드는 Actions, 서버는 받기만

처음부터 정한 게 하나 있어요. **서버에서 빌드하지 않는다.** 서버는 작은 클라우드 인스턴스 한 대라서, 거기서 이미지를 만들게 하면 배포할 때마다 서버가 바빠져요.

그래서 빌드 워크플로가 `main` 푸시마다 이미지를 만들어 GitHub 의 컨테이너 레지스트리(ghcr.io)에 올려요. 태그는 두 개예요. `latest` 하나, 그리고 커밋 해시 하나요. 커밋 해시 태그가 있으니 되돌릴 때는 그 태그로 같은 절차를 한 번 더 밟으면 돼요.

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
# ...
      - name: Set lowercase image name
        run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
# ...
          tags: |
            ${{ env.IMAGE }}:latest
            ${{ env.IMAGE }}:${{ github.sha }}
```

중간의 소문자 변환 줄은 처음엔 없었어요. 이미지 이름은 소문자만 받는데 저장소 계정 이름에 대문자가 섞여 있어서, 첫 버전 워크플로는 이름 그대로 넣었다가 고쳤어요. 계정 이름에 대문자가 있다면 이 줄을 처음부터 넣으세요.

처음 구성은 Podman 이었어요. 첫 커밋의 배포 안내도 Podman 기준이었고요. 지금 운영 서버는 도커로 돌아요. 컨테이너 파일과 이미지는 그대로라 명령만 바뀌었어요.

## 새 버전을 내보내는 절차

서버에서 밟는 순서는 이게 전부예요.

```bash
# 0) 스키마가 바뀌는 배포면 DB 백업
docker cp tokenbill:/data ./tokenbill-data-backup-$(date +%Y%m%d)

# 1) Actions 빌드가 끝난 걸 확인하고 이미지 받기
docker pull ghcr.io/<계정>/tokenbill:latest

# 2) 컨테이너 교체 (볼륨과 비밀값은 그대로)
docker stop tokenbill && docker rm tokenbill
docker run -d --name tokenbill -p 8000:8000 -v tokenbill-data:/data \
  -e SECRET_KEY="<서버에 따로 보관한 값>" --restart unless-stopped \
  ghcr.io/<계정>/tokenbill:latest

# 3) 확인
docker logs --tail 30 tokenbill
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
```

데이터를 지키는 장치는 두 가지예요. DB 는 컨테이너 안이 아니라 `tokenbill-data` 라는 도커 볼륨에 있어서, 컨테이너를 지우고 새로 띄워도 남아요. 그리고 비밀값(`SECRET_KEY`)은 저장소에도 이미지에도 없고, 서버의 파일 한 줄에만 있어요. 띄울 때 환경변수로 넘겨요.

이 비밀값은 **한 번 정하면 바꾸지 마세요.** 사용자가 등록한 프로바이더 API 키를 이 값으로 암호화해 두거든요. 값이 바뀌면 저장된 키를 하나도 못 풀어요. README 에도 굵게 적어 둔 경고예요.

HTTPS 는 앞단에 리버스 프록시를 두는 방식이에요. Caddy 라면 설정 두 줄로 끝나요.

## 로컬 도구: npm 패키지 하나

로컬 도구는 서버로 가지 않아요. 대화 내용은 내 PC 에만 둔다는 설계 약속 때문이에요. 그래서 배포 대상이 서버가 아니라 npm 이에요.

처음 쓰는 사람이 밟는 경로는 이래요.

1. tokenbill.my 에 가입하고 업로드 토큰을 받는다
2. AI 도구에 MCP 서버로 등록한다
3. 새 AI 창을 연다. 그때부터 창마다 업로더가 붙어 사용량을 올리고, 대화 뷰어와 작업 보드가 내 PC 에서 열린다

```bash
claude mcp add -s user tokenbill -- npx -y tokenbill-mcp@latest --token <업로드 토큰>
```

`@latest` 를 붙여 두었기 때문에 새 버전을 올리면 사용자는 따로 업데이트하지 않아도 다음 창부터 새 버전을 받아요. 그래서 git 기록을 보면 기능 커밋마다 `package.json` 의 버전이 같이 올라가요.

배포 패키지에 들어가는 파일은 `files` 로 정해 두었어요. 테스트 폴더 두 곳은 여기서 빼서, 사용자 PC 에 테스트 코드가 딸려 가지 않게 했어요.

## 첫 publish 에서 막힌 일

1.1.6 을 처음 올리려다 막혔어요. `package.json` 의 실행 파일 경로를 `./uploader/index.js` 처럼 `./` 로 시작하게 적어 두었는데, npm 11 은 publish 할 때 이걸 잘못된 실행 파일 경로로 보고 **빼 버려요.** 그러면 패키지는 올라가도 `npx tokenbill-mcp` 가 실행되지 않아요.

고친 건 한 줄이에요.

```json
"bin": {
  "tokenbill-mcp": "uploader/index.js"
}
```

`npm pkg fix` 가 이걸 알아서 고쳐 줘요. npm 에 처음 올리는 패키지라면 publish 전에 이 명령을 한 번 돌리세요. 오류 없이 올라가고 실행만 안 되는 문제라서, 올린 뒤에 직접 `npx` 로 한 번 실행해 보기 전에는 몰라요.

AI 에게 배포를 맡길 때는 이렇게 시키세요.

```
이 서비스의 배포 절차를 README 에 명령 그대로 적어 줘.
비밀값은 저장소와 이미지에 넣지 말고 띄울 때 넘기게 하고,
되돌리는 방법도 같은 절차로 한 줄 적어 줘.
npm 패키지라면 publish 전에 npm pkg fix 를 돌리고, 올린 뒤 npx 로 직접 실행해 확인해 줘.
```

배포 절차가 README 에 명령으로 남아 있으면, 몇 주 뒤에 다시 배포할 때 AI 도 저도 그걸 읽고 그대로 밟으면 돼요.
