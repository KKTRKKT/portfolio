# Codex 인계: 모두닥 지원서 포트폴리오 작업 (2026-11-20 15:55)

Claude Code 세션에서 하던 일을 Codex가 이어받는다. 응답은 한국어로, 짧게. 사실이 아닌 내용은 절대 쓰지 않는다(근거 파일·커밋으로 확인한 것만). 사용자와는 **한 항목씩 선택지로 물어보며** 같이 고치는 방식으로 진행한다(사용자가 원하는 방식). 선택지에는 "면접관이 흥미로워할 기술적 판단"이 드러나는 사례를 우선 제시한다(사용자 피드백: 단순 버그 수정은 흥미롭지 않다고 함). 사용자가 원하면 전체 흐름부터 쉽게 풀어서 설명한다.

## 1. 지금 상태

- 지원: 모두닥 Problem Solver (Engineering Focused) 인턴, 마감 2026-11-30 23:59.
- 지원서: https://modoodoc.career.greetinghr.com/ko/o/159507/apply (Chrome 탭에 채워 둔 상태, **아직 제출 안 함**).
  - 이력서 칸: 포트폴리오 PDF(현재 올라간 것 = `portfolio_v6_latest.pdf`, 1,762,613바이트. 런크크 핵심 기능 개편 **전** 판).
  - 자기소개서 칸: `cover_v5.pdf`(확정본, 50,029바이트).
  - 이메일 인증은 사용자가 직접. 제출은 사용자가 "필수 동의 체크하고 제출"이라고 할 때만, 필수 동의만 체크(선택 동의 2개는 체크하지 않음).
- 포트폴리오 저장소: `C:\Users\SSAFY\Documents\GitHub\portfolio` (branch main). 대상 파일 `src/modoodoc.html`.
  - 최신 커밋 `0153fc0` (런크크 핵심 기능 6행). **실제 사이트에는 `aac772a`까지만 배포됨.** `3effb66`(런크크 기간 2026.10 – 2026.11)과 `0153fc0`은 미배포.
  - 실제 사이트: https://portfolio.kktrkkt.dev/modoodoc.html (noindex 유지 필수).

## 2. 남은 일 (순서대로)

1. **COIP 핵심 기능 표 다시 쓰기** (아래 3장). 사용자와 한 행씩 선택지로.
2. 런크크 표(이미 반영)와 COIP 표를 로컬 미리보기로 보여 주기.
3. 이력서 PDF 다시 만들기 → 지원서 이력서 칸에 다시 올리기 → `C:\Users\SSAFY\Downloads\이성현_이력서_포트폴리오_최종.pdf` 덮어쓰기.
4. 사용자 승인 받고 배포(배포는 매번 승인 필요).
5. 사용자에게 아직 답 못 받은 질문:
   - 경력 직함: 원티드 "선임엔지니어" vs 포트폴리오 "대리"(지금 대리).
   - "5년 9개월"(Java 설명, og:description) → 2020.03–2025.12면 5년 10개월. 고칠지.
   - 메인 페이지 `src/index.html`의 "약 6년차 백엔드 개발자"와 프로젝트별 "백엔드" 표기 고칠지(사용자는 알투소프트에서 백엔드를 안 했다고 함. 경력은 "SI 개발").
   - 지원서 추가질문 3번 첫 문장 "약 5주 동안 그랬습니다"를 남길지.
   - 런크크 종료 월을 2026.11로 적었는데 맞는지.

## 3. COIP 핵심 기능 (진행 중)

사용자가 고른 후보 8개: 실시간 차트(고침), 자동매매와 캔들 동기화(고침), Upbit 시세 공유 연결, Upbit 응답 캐싱, 사용자별 호출 제한, 선물 거래, 백테스트, AI 전략 어시스턴트. (실시간 채팅, PgBouncer, Upbit 프록시, staging 비용은 빼기로 함.)

COIP 저장소 `C:\Users\SSAFY\Documents\GitHub\auto-trading\coip` 조사 결과(작업 트리는 옛 커밋 detached, 사실은 `git show origin/main:<path>`로 확인). 작성자: Lee Sung Hyun(사용자, 394커밋), skgur07(팀원, 147커밋).

**사용자에게 먼저 알려야 할 사실(전제와 다름)**
- **선물 거래는 구현 안 됨.** `apps/futures` 이력 없음, 설계 문서만(`docs/PHASE_2A_FUTURES_IMPLEMENTATION.md`, `docs/prd/10-futures.md`). UI는 비활성 탭. 넣으려면 "설계만"이라고 써야 함. 빼는 것을 권할 것.
- **Upbit 시세 공유 연결·응답 캐싱·사용자별 호출 제한은 팀원 skgur07이 구현**(사용자는 기존 버킷을 재사용해 Upbit 전역·전략·백테스트·AI 챗 제한을 붙임). 본인 기여로 쓰면 안 됨. 사용자에게 확인.
- **"Upbit 호출 99%↓"는 측정값이 아니라 설계 문서 예시 계산**(`docs/rate-limit/RESPONSE_CACHING.md:55-75`). 캐시 stampede 방어는 프록시에 구현 안 됨.
- **현재 포트폴리오 COIP 자동매매 행의 "467개 이상의 시험"은 근거를 못 찾음.** 고쳐야 함. main 기준 테스트 함수 1274개, 전체 스위트 SQLite 1326 / Postgres 1329 통과(`b045cb3`).
- AI 어시스턴트는 2026-08-04 `7b914d4`에서 SSAFY GMS(Claude) 제거, 프로바이더 추상화(기본 Azure OpenAI gpt-4.1-mini).
- 2026-08 이후 운영은 GKE가 아니라 Azure ACA(인계 문서). 포트폴리오 GKE 표기는 기간과 함께 써야 정확.

**행별 근거 (모두 Lee Sung Hyun 작업, 3~5 제외)**
1. 실시간 차트
   - `818bd29`(08-11): `upsert_candles`가 이름과 달리 INSERT만 해서 형성 중 봉이 첫 수신값으로 고정. 운영 DB KRW-BTC 200봉 대조: 1분봉 66/200, 60분봉 100/200(거래량이 실제의 0.0% 수준), 일봉 6/200 불일치. `ON CONFLICT DO UPDATE`로 수정. 기존 멱등 시험이 행 개수만 봐서 통과시켰던 것을 값 비교로 고침.
   - `8c7f614`: 전략이 봉 마감이 아니라 봉 열린 순간 평가돼 백테스트와 라이브가 달랐음. 직전 마감 봉 계산 + `cache.add` 키로 봉당 1회만.
   - `0ccdd64`(08-12): 구멍 탐지(간격 20배 초과), 일일 20개 마켓 표본 대조 드리프트 감시(불일치 5% 초과 시 ERROR). 계기: 36일 공백(클러스터 이전 중 beat 미기동)과 upsert 결함.
   - `b045cb3`: 밈코인 거래량 float 정밀도 손실, `parse_float=Decimal`로 해결. 시험 1326/1329 통과.
   - 시험: drift 9, precision 6, cache_freshness 3, interval_consistency 4.
2. 자동매매와 캔들 동기화
   - `c0f2390`(06-25) 커밋 메시지: 260개 마켓 매분 폴링이 Upbit ~8 req/s 천장에 막혀 큐가 분당 +5씩 적체. Singleton 락, 실패 마켓만 재시도, 수요 기반 동기화(Redis ZSET, TTL 600초), 큐 격리로 해결. (측정 로그는 없음, 커밋 메시지 수치)
   - `27c04fd`: Upbit 전역 토큰 버킷 capacity 8, 8/s, 최대 5초 대기 후 fail-open, 429면 1회 재시도.
   - `tick_one`: `cache.add` 락 + `select_for_update` 2차 방어. 5분 안전망 tick.
   - 주의: 수요 기반 동기화 플래그 `CANDLES_ON_DEMAND_SYNC` 기본 OFF, 운영 값 미확인.
3. Upbit 시세 공유 연결(skgur07 `d07bec2`): Pod당 Upbit WS 1개, 재연결 백오프 3→60초, ticker 그룹 fan-out, 시험 28개. 효과 측정 없음.
4. Upbit 응답 캐싱(skgur07 `4fbfb41`): 경로별 TTL(1분봉 3초 … 월봉 1800초, 과거 데이터 7일), X-Cache 헤더로 hit/miss 로그.
5. 사용자별 호출 제한(skgur07 `3dc1c1b`): Redis Lua 토큰 버킷, Lua → 캐시 → fail-open 3단. 사용자가 붙인 것: Upbit 전역 8/8s, 전략 생성 5/분, 백테스트 3/분, AI 챗 분당 10.
6. 선물 거래: 미구현(위 참고).
7. 백테스트: blake2b 시드로 결정론, 지표는 공용 `INDICATORS`만 사용(자체 구현 금지), 매칭 엔진은 재사용 안 함, 슬리피지 없음, 최대 180일/3000봉.
   - `eb03d69`: 범위에 캔들이 하나라도 있으면 백필을 건너뛰어 180일 백테스트가 캔들 5개로 실행됨. 동기 백필 + 백필을 트랜잭션 밖으로(Upbit I/O 중 DB 커넥션 안 잡음) + 가드 원자화로 해결. E2E 캔들 5 → 380개.
   - `d66f2c2`: 뷰 트랜잭션 안 백필 IntegrityError가 바깥 트랜잭션을 깨뜨림, savepoint로 해결.
   - 시험 `test_backtest.py` 71개, strategy 앱 240개.
8. AI 전략 어시스턴트: 툴 3개(분석, 추천, 초안), 툴 반복 최대 5회, 초안은 DB에 안 쓰고 룰 화이트리스트 검증, 사용자 입력 `<user_query>`로 감싸 인젝션 방지, 분당 10회·일 20만 토큰.
   - `01a1fb8`: AI가 넘긴 market 값이 검증 없이 Upbit 호출로 흘러감(SSRF·캐시 오염 위험), 검증 추가.
   - `8ea8d9d`: SSE 요청이 DRF 콘텐츠 협상에서 406. 시험 클라이언트가 Accept를 안 보내 못 잡았던 것.
   - `4682d47`, `d5724a3`: 비정상 종료 시 토큰이 저장 안 돼 일일 예산에서 빠지던 문제 등. 시험 146개, 커버리지 96%.

COIP 표 HTML: `src/modoodoc.html`에서 두 번째 `<h4 class="p-sub">핵심 기능</h4>` 아래 `<table class="feat">`. 칸 헤더를 런크크처럼 "기능 | 문제 | 해결 | 결과"로 바꾼다(`data-label="해결"`). 행 형식:
`<tr><th scope="row"><b>이름</b><span>설명</span></th><td data-label="문제">…</td><td data-label="해결">…</td><td data-label="결과">…</td></tr>`

## 4. 이미 끝난 일 (이번 세션)

- 사용 기술 "기술 | 이유" 표(런크크·COIP), "컨설턴트님", 실사용 피드백 문장 삭제: 배포됨.
- 알투소프트 경력 "SI 개발" + 원티드 이력서 기준 프로젝트 8개 연표: 배포됨.
- 런크크 기간 2026.10 – 2026.11 (`3effb66`, 미배포).
- 런크크 핵심 기능 6행 (`0153fc0`, 미배포): 실시간 배틀런(Redis Lua 동시 매칭), 크루런(커밋 후 변경 신호 + 주기 조회 제거), 셀카 아바타 생성(undici 300초 대기 시간), 러닝량 그을림(피부 층만), 기록 대결(앱·서버 계약 파일), 워치 앱(근접 알림 2초 재전송·3초 자동 멈춤). 이 중 배틀런·크루런·기록 대결·워치는 설계에서 막은 것이라 "~할 수 있었습니다"로 씀.

## 5. 명령

로컬 미리보기(서버가 꺼져 있으면 띄운다):
```bash
cd C:/Users/SSAFY/Documents/GitHub/portfolio
npx parcel build src/modoodoc.html --public-url ./ --dist-dir <임시폴더>/pf-dist --no-cache
cd <임시폴더>/pf-dist && python -m http.server 5180 --bind 127.0.0.1
# http://127.0.0.1:5180/modoodoc.html
```

이력서 PDF(인쇄용 페이지 만들고 Chrome headless로 인쇄):
```bash
# pf-dist/modoodoc.html에서 print.html 생성:
#  - '<article class="proj">' → '<article class="open proj" data-default-open>'
#  - '</head>' 앞에 portfolio-notes/codex-handoff/print_css.txt 내용 삽입
"C:/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer \
  --virtual-time-budget=8000 --print-to-pdf=<ASCII 경로>.pdf http://127.0.0.1:5180/print.html
# Chrome은 한글 출력 경로에 못 쓴다. ASCII 이름으로 뽑고 복사. 6쪽(1쪽 소개·기술, 2쪽 이력)이면 정상.
```
지원서에 올릴 때 파일명은 `이성현_이력서_포트폴리오.pdf`. 같은 파일이 잠기면(Device or resource busy) 새 폴더에 복사해서 올린다. 올린 뒤 JS로 확인:
`[...document.querySelectorAll('main form input[type=file]')].map(i=>i.files[0].name+':'+i.files[0].size)`

배포(사용자 승인 후에만):
```bash
cd C:/Users/SSAFY/Documents/GitHub/portfolio
npx parcel build --public-url https://portfolio.kktrkkt.dev --dist-dir <새 폴더> --no-cache
cp dist/CNAME <새 폴더>/CNAME
npx gh-pages -d <새 폴더> -m "deploy: …"
# 확인: curl -s "https://portfolio.kktrkkt.dev/modoodoc.html?nc=$RANDOM" | grep -c noindex  (1이어야 함)
```

## 6. 지켜야 할 것

- 비밀번호·인증번호 입력 금지(사용자가 직접). 전화번호를 공개 페이지에 쓰지 않음.
- 비공개 저장소(sw-sdlc-skills, GitLab) 링크 금지. 모두닥 브랜딩 흉내 금지. noindex 유지.
- 배포·제출·푸시 등 외부로 나가는 일은 매번 사용자 승인.
- 문장은 보통의 쉬운 한국어, 과장 없이. 사용자가 고른 문장은 그대로 쓴다.
- 자기소개서 확정본은 `cover_final.txt` / `cover_v5.pdf`(건드리지 않음).
