---
title: 'Weekly AI 6주차: Gemini에 일을 통째로 맡기고, GPT-6.2는 문서를 더 잘 만들어요'
question: 이번 주 AI 소식 중 내 일에 쓸 만한 건 뭔가요
date: '2026-11-23'
topic: weekly-ai
kind: digest
series: Weekly AI
order: 6
summary: Gemini의 작업 모드가 한국에도 무료로 풀리기 시작했고, GPT-6.2는 슬라이드와 엑셀을 양식에 맞춰 만드는 쪽으로 좋아졌어요. AI가 모두에게 같은 조언을 한다는 실험, 내 PC에서 돌리는 Inkling 2 Mini, Gemini API의 Tool Retrieval도 함께 정리했어요.
materials: 등록 피드의 지난주 글
tags: [Gemini, ChatGPT, 로컬 AI, 프롬프트, 에이전트 도구]
---

이번 주는 "답해 주는 AI"보다 "일을 끝내 주는 AI" 쪽 소식이 눈에 띄었어요. 그런데 같은 주에, AI의 추천을 그대로 받으면 남들과 똑같은 답을 받게 된다는 실험도 나왔어요.

### Gemini의 작업 모드가 한국에서도 무료로 풀려요

출처: [Google 블로그](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/)

구글이 11월 17일부터 Gemini 4 Hydrogen을 쓰는 작업 기능을 미국, 일본, 한국, 캐나다, 호주, 인도에 무료로 배포하기 시작했고, 고급 기능 한 묶음은 미국부터 열어요. 앱에서 Chat을 Task로 바꾸면 메일과 캘린더를 이어 일을 처리하고, 작업은 계정마다 따로 떼어 둔 가상 머신에서 돌면서 중요한 단계 앞에서 멈춰 확인을 받도록 만들었다고 해요.

**써 볼 수 있어요.** 직장인이라면 Gemini 앱에 Task 전환 버튼이 보이는지부터 확인하세요. 보이면 일정이 잔뜩 적힌 개인 메일 하나를 골라 "여기 나온 날짜를 전부 캘린더에 넣고, 겹치는 일정이 있으면 알려 줘"라고 시켜 보세요. 끝나면 날짜와 시간을 메일 원문과 한 번 대조하고요. 전화 걸기나 결제 같은 사례도 글에 나오지만, 어느 기능이 한국에서 바로 되는지는 앱에서 확인해야 해요. 회사 메일은 사내 규정을 보기 전에는 넘기지 마세요.

### GPT-6.2가 나왔고, 내세운 건 슬라이드·엑셀·문서예요

출처: [OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol)

OpenAI가 어려운 일을 위한 GPT-6.2 Astra와 일상 업무용 GPT-6.2 Sol을 냈고, Astra는 슬라이드 양식을 원본 파일은 물론 화면 캡처로만 줘도 배치와 색, 글자 크기까지 맞춘다고 소개했어요. API 값은 Astra가 100만 토큰당 입력 8달러, 출력 40달러로 앞 모델보다 20% 내렸고, Sol은 6.1 Sol과 같아요.

**써 볼 수 있어요.** 직장인이라면 다음 보고서를 만들 때 회사 양식이 보이는 빈 슬라이드를 한 장 캡처해서 함께 주고 "이 양식 그대로 세 장, 제목은 결론 한 문장으로"라고 시켜 보세요. 개발자라면 평소 일은 Sol로 시작하는 게 맞아요. 코드 변경을 채점하는 FrontierCode 2.0에서 Sol은 Astra와 0.5점 차이인데 비용은 5분의 1쯤이에요. 다만 이건 OpenAI가 고른 결과예요. [Simon Willison](https://simonwillison.net/2026/Nov/17/gpt62-astra-and-sol/)은 새 모델의 평판이 아직 엇갈리고, 말하는 방식이 헷갈린다는 불만도 있다고 적었어요. 내 일감 두세 개로 직접 비교하고 옮기세요.

### AI는 모두에게 같은 조언을 해요

출처: [a90.com 실험 글](https://a90.com/experiments/same-advice/)

AI 65종에 같은 질문을 열 번씩 던졌더니 "인생을 바꿀 책 한 권"은 100번 중 73번이 같은 책이었고, 사업 아이디어는 100번 중 76번이 구독 박스였어요. 독창적으로 답하라고 시키거나 다른 언어로 물어도 소용이 없었고, 나를 구체적으로 알려 주거나 열 개를 뽑게 한 뒤 직접 고르는 쪽이 통했다고 해요.

**써 볼 수 있어요.** 직장인이라면 이벤트 이름, 기획 아이디어, 카피를 물을 때 "하나 추천해 줘" 대신 "서로 다른 방향으로 열 개, 각각 한 줄 이유와 함께"로 바꾸세요. 고르는 건 내가 하고요. 거기에 우리만 아는 조건을 둘 이상 붙이세요. 이 실험에서 직업과 사는 곳 정도의 한 줄 소개는, 같은 소개를 한 사람들과 또 같은 답을 받는 데서 그쳤어요. 페르소나를 만들어 달라고 할 때도 나이와 직업은 우리 고객 자료에서 가져와 직접 넣으세요. AI가 지어낸 사람 3,151명 가운데 69%가 서른네 살이었어요.

### 내 PC에서 돌리는 AI에 새 선택지, Inkling 2 Mini

출처: [Hugging Face 블로그](https://huggingface.co/blog/inkling2mini), [GPU Partner 입문 가이드](https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth)

Thinking Machines Lab이 글과 이미지를 함께 받는 26B급 모델 Inkling 2 Mini를 공개했고, Hugging Face는 직접 써 본 느낌으로는 Qwen 3.8 27B와 적어도 비슷하지만 검증이 더 필요하다고 했어요. 입문 가이드에 따르면 Windows에서 Unsloth Desktop을 깔고 그래픽 카드 메모리에 맞는 파일을 고르면 되고, 내려받는 시간을 빼면 10~15분이 걸려요.

**써 볼 수 있어요.** 직장인이라면 작업 관리자를 열어 GPU 메모리부터 보세요. 가이드가 옮긴 Unsloth의 숫자로는 권장하는 4비트 파일에 17~18GB가 필요해서 24GB 카드면 통째로 올라가고, 8~12GB 카드라면 Qwen3.5-9B나 Gemma 4 12B 같은 작은 모델에서 시작하면 돼요. 설치했다면 밖에 올리기 꺼려지던 개인 메모 한 편을 요약시켜 보고, 평소 쓰던 AI의 요약과 나란히 놓고 빠진 내용을 찾아보세요.

### 도구가 많은 에이전트라면, 설명서를 필요할 때만 읽혀요

출처: [Google 블로그](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)

Gemini API에 Tool Retrieval이 미리보기로 들어와서, 도구 이름과 설명만 먼저 보여 주고 매개변수 정의는 모델이 그 도구를 찾을 때 불러와요. 따로 받는 요금은 없고 Gemini 3.6 이후 모델에서 되며, 원격 MCP 서버에도 같은 설정을 걸 수 있어요.

**써 볼 수 있어요.** 개발자라면 요청에 `tool_search` 도구를 하나 더하고, 가끔 쓰는 도구에만 `defer_loading: true`를 붙여 보세요. 자주 쓰는 도구는 그대로 두고요. `tool_search`를 켜면 고정 토큰이 조금 붙으니 도구가 몇 개뿐이면 이득이 없을 수 있어요. 켜기 전과 후의 입력 토큰을 같은 요청 열 건으로 재 보고 결정하세요. 그리고 이제는 도구 설명 한 줄이 선택을 좌우하니, 설명부터 다시 읽어 보세요.

다음 주에는 Gemini의 고급 작업 기능이 미국 밖으로 넓어지는지 지켜볼게요.
