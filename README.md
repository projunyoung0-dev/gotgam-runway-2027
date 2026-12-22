# 곶감!! — GOTGAM!! (prototype v0.9)

> **"The scariest thing in the village is a dried persimmon."**
> Runway AI Festival 2027 · **Gaming** track · playable prototype · 0원 제작

한국 설화 **〈호랑이와 곶감〉**(한국민족문화대백과사전 `E0063735`)을 1버튼 아케이드 게임으로 만든 프로토타입입니다.
플레이어는 **곶감**이 되어, 자신을 무서워하는 호랑이 앞에서 숨을 크게 들이쉬고 **"곶감이다!"**를 외쳐 3밤을 버팁니다.

- **상태:** 플레이 가능한 프로토타입 v0.9 (타이틀 → 인트로 → 3밤 → 새벽 엔딩 / 게임오버 / 재시도까지 전 루프 검증 완료)
- **제출 여부:** ❌ **아직 aif.runway.com에 제출하지 않음** (검증·기획·프로토타입 단계)
- **외부 결제:** 0원 (외부 유료 API·유료 크레딧·유료 에셋 없음)

---

## 1. 바로 실행하기

```bash
cd projects/runway-game-2027
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기 (데스크톱 Chrome/Edge/Safari 권장, 폰은 가로 회전 권장)
```

파일을 더블클릭(`file://`)해도 대부분 동작하지만, 폰트·오디오를 정상 로드하려면 위처럼 **로컬 서버**로 여는 것을 권장합니다.

### 조작
| 동작 | 키보드 | 마우스·터치 |
|---|---|---|
| 숨 들이쉬기(차징) → 외치기 | **누르고 있다가 놓기** (Space) | 화면 아무 곳이나 **길게 누르고 있다가 놓기** |
| 한 손 모드 (`TAP MODE`) | HUD의 **TAP MODE** 켠 뒤: 한 번 눌러 차징, 다시 눌러 외치기 | 동일 |
| 곶감 모드 (기력 100%) | **G** (또는 버튼 클릭) | 화면 아래 **GOTGAM MODE** 버튼 |
| 호랑이 AI 두뇌 패널 | **I** (또는 HUD **AI BRAIN**) | HUD **AI BRAIN** |
| 사운드 on/off | HUD **SOUND** | HUD **SOUND** |
| 시작·스킵·다음 | Space / Enter | 버튼 |

### 룰 요약
- 잉크 링이 커지고(최대 반경 490px), **호랑이 코가 링 안에 들어왔을 때 놓으면 `GOTGAM!!`**. 링 가장자리(78~100%)에 걸치면 **PERFECT**.
- 빈손으로 외치면 **whiff** → 0.8초 목 잠김 + 콤보 리셋.
- 호랑이는 **3밤**에 걸쳐 두려움 바를 다 채우면 도망침 (6 / 8 / 10 포인트, PERFECT는 +3 · 일반 +2).
- 곶감(목숨)은 **3개**. 호랑이가 코앞(74px)까지 오면 `CHOMP!` → 1개 잃음. 0개면 게임 오버.
- 만충 차징을 0.55초 넘게 붙잡으면 자동으로 외쳐짐(버티기 제한).
- PERFECT로 **GOTGAM POWER**가 차면 **G**: 호랑이의 상상 속 괴물(6종 중 하나)로 변신, 6.5초 동안 **×3 점수 · ×2 두려움**.
- **TIGER BRAIN**: 호랑이 머릿속에 실제로 도는 6입력→1출력 신경망(온라인 학습). 당신이 외칠 확률을 예측해 >60%면 **BAIT!** 페이크를 겁니다.

---

## 2. 무엇이 들어 있나 (파일)

```
projects/runway-game-2027/
├── index.html                  # 게임 전체 (단일 HTML, 외부 JS 라이브러리 0개)
├── README.md                   # 이 문서
├── assets/
│   ├── bg_night.jpg            # AI 생성 배경 (한옥 마을 · 밤 · 감나무 · 곶감 건조대) 1600px
│   ├── fear_dokkaebi.jpg       # AI 생성 '공포의 형상' 6종 (도깨비)
│   ├── fear_gumiho.jpg         #   구미호
│   ├── fear_bulgae.jpg         #   불개
│   ├── fear_imugi.jpg          #   이무기
│   ├── fear_haetae.jpg         #   해태
│   ├── fear_eggghost.jpg       #   달걀귀신
│   ├── bgm_night.mp3           # AI 생성 밤음악 (46초, 장구·북·가야금+발랄한 긴장)
│   ├── bgm_dawn.mp3            # AI 생성 새벽음악 (30초)
│   ├── vo_intro_en.mp3         # AI 음성 영어 인트로 (13초, Aoede)
│   └── vo_gotgam_ko.mp3        # AI 음성 "곶감이다! 우와앙!" (3초, ko-kr-podcaster-4)
├── screenshots/                # 실제 헤드리스 Chromium 플레이 테스트 스크린샷 13장
└── tests/                      # 같은 테스트를 다시 돌릴 수 있는 스크립트 2개 + README
```

- 폰트: Google Fonts **Black Han Sans · Bangers · Jua · Gowun Batang · Nanum Pen Script** (모두 SIL Open Font License, 무료)
- 이미지·음악·음성 원본 PNG는 `downloads/runway_gaming_2027/ai_assets_src/`에 보관.
- AI 생성 프롬프트·제작 기록은 `downloads/runway_gaming_2027/00_Runway_Gaming_2027_기획안.md` 부록에 그대로 적어 두었습니다.

---

## 3. AI 기술 (정직한 목록)

| 층위 | 구현 | 어디서 확인하나 |
|---|---|---|
| **게임 안의 ML** | **Tiger Brain** — 6입력(bias, 코 거리, 차징량, 차징 중 여부, 최근 외침 거리 EMA, 외친 뒤 경과시간) → 1출력 로지스틱 유닛. 플레이 중 매 프레임 라벨(0.38초 안에 외칠지)로 SGD 온라인 학습. 240프레임 히스토리. 예측 >0.60일 때 호랑이가 `BAIT!` 페이크 | HUD `TIGER BRAIN` 상시 표시 + `AI BRAIN`(키 `I`) 인스펙터에서 실제 가중치·샘플 수·정확도·예측 확률 실시간 확인 |
| **게임 내 상상(아트)** | AI가 그린 '호랑이의 상상 속 곶감' **공포의 형상 6종**(한국 민화풍) — 곶감 모드에서 무작위 등장 | `assets/fear_*.jpg`, 곶감 모드 스크린샷 |
| **AI 이미지** | 밤 배경(한옥·달·감나무), 공포 형상 6종 | `assets/*.jpg` |
| **AI 음악** | 밤 BGM 46초 루프, 새벽 BGM 30초 | `assets/bgm_*.mp3` |
| **AI 음성** | 영어 내레이터 인트로, 한국어 "곶감이다!" | `assets/vo_*.mp3` |
| **AI 텍스트** | 호랑이 일기 3편, 형상 6종의 카피, 기획·제출 문구, 이 게임의 코드 | 본 게임·기획안 |
| **사람의 역할** | 콘셉트·유머·방향 결정(최준영님 — 산악 골프장 캐디), 최종 선택·검수 | — |

> 주의(정직성): 프로토타입의 코드·에셋·음악·음성은 **AI가 0원으로 생성**한 것이고, 이 문서에 도구/프롬프트를 기록했습니다. **Runway 도구는 아직 사용하지 않았습니다** (필수도 아님 — 2027 Gaming 약관은 Runway 사용을 요구하지 않음). 케이스 스터디·등록 폼에서 "무엇을 어떤 AI로 만들었는지"를 사실대로 쓰면 됩니다.

---

## 4. 검증 결과 (2026-12-22 KST, 헤드리스 Chromium)

`tests/playtest_full_run.py`, `tests/playtest_edge_mobile.py` (Playwright + Chromium headless, 1280×720 · 실행법은 `tests/README.md`)

| 시나리오 | 결과 |
|---|---|
| 타이틀 → HOW TO PLAY → PLAY → 인트로 → SKIP | ✅ |
| HOLD 모드(마우스 down→0.7초→up) | ✅ charging=True, charge=0.80 |
| 빈손 외치기(whiff) ×3 | ✅ whiffs=3, cooldown 0.58~0.8s |
| 호랑이에게 3번 먹힘 → CHOMP → 게임오버 → TRY AGAIN | ✅ lives 0 → `over` → `play` (lives 3) |
| 자동 플레이로 3밤 완주 (TAP MODE) | ✅ **점수 7,880 · 두려움 3밤 클리어 · PERFECT 3 · BAIT 5회 · 곶감 모드 1회(도깨비) · 목숨 3 → 새벽 엔딩** |
| Tiger Brain 학습 | ✅ 테스트 중 samples 612 · accuracy 90% · learned trigger ≈ 335px (플레이어 타이밍에 따라 변동) |
| 모바일 390×844 (터치, TAP MODE) | ✅ 스케일·터치 차징 동작, 가로 회전 힌트 표시 |
| 콘솔 에러·실패 요청 | ✅ 0건 / 0건 |

**검증하지 못한 것:** 헤드리스 테스트는 음소거(mute-audio) 환경이라 **소리가 사람 귀에 어떻게 들리는지는 청취 검증하지 못했습니다.** 오디오 파일 로드·요청 실패 0건·재생 에러 0건만 확인. 실제 브라우저에서 한 번 들어봐 주세요. 또 Safari/Firefox 실기기, 실제 폰 기기는 이 테스트에 포함되지 않았습니다.

### 스크린샷 (`screenshots/`)
| 파일 | 장면 |
|---|---|
| `01_title.png` | 타이틀 — "곶감!! / GOTGAM!! / The scariest thing in the village is a dried persimmon." |
| `01b_howto.png` | HOW TO PLAY 5단계 |
| `02_intro.png` | 인트로 (AI 영어 나레이션 + 한글 자막) |
| `03_charging_ring.png` | 차징 중 — 잉크 링 + **AI BRAIN 인스펙터**(실제 가중치) + TIGER BRAIN HUD |
| `04_gotgam_hit.png` | `GOTGAM!!` 적중 — PERFECT · 콤보 ×10 · 호랑이 `!!` |
| `60_gotgam_mode.png` | 곶감 모드 — "호랑이의 상상 속 곶감: 도깨비!!" (AI 그림) ×3 점수 |
| `03_night_card.png` / `04_night_card.png` | 밤 클리어 — 호랑이의 일기 (1·2일차) |
| `90_dawn.png` | 새벽 엔딩 — "It was sweet." + 기록 |
| `92_chomp.png`, `93_game_over.png` | CHOMP! → 게임오버 |
| `95_mobile_title.png`, `96_mobile_play.png` | 모바일(390×844) 세로 |

---

## 5. GitHub Pages에 0원 배포하기 (⚠️ 아직 배포·push 안 함)

> 이 폴더는 **로컬에만** 있습니다. 공개 게시는 사용자(최준영님)의 결정이므로 대신 push하지 않았습니다.
> GitHub 계정 연결은 `@projunyoung0-dev`로 되어 있습니다.

가장 쉬운 방법(웹 UI, 명령어 없이):
1. GitHub에서 새 저장소 생성 — 이름 예: `gotgam-runway-2027`, **Public**.
2. 저장소 → **Add file → Upload files** → `index.html`, `README.md`, `assets/` 폴더(안의 파일 전체)를 드래그해서 업로드 → Commit.
3. 저장소 → **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/(root)` → Save**.
4. 1~2분 뒤 `https://projunyoung0-dev.github.io/gotgam-runway-2027/` 접속 확인 (시크릿 창·폰에서도 확인).
5. 이 URL을 제출 폼의 **Game link**에 넣습니다.

명령어로 하는 방법:
```bash
cd projects/runway-game-2027
git init -b main
git add index.html README.md assets screenshots
git commit -m "GOTGAM!! — Runway AI Festival 2027 Gaming prototype v0.9"
git remote add origin https://github.com/projunyoung0-dev/gotgam-runway-2027.git
git push -u origin main
# GitHub → Settings → Pages → Deploy from a branch → main / root
```
> `screenshots/`는 용량(약 10MB)이 있으니 Pages에는 `assets/`·`index.html`만 올려도 됩니다(스크린샷은 제출 폼의 Additional media 링크용으로 Drive/저장소 아무 곳이나).

**배포 체크:** 시크릿 창에서 로드 · 콘솔 에러 0 · 폰 가로에서 플레이 · 소리 on · 공유 링크가 로그인 없이 열림 · `index.html`의 상대경로(`assets/...`) 그대로 동작.

---

## 6. 프로토타입 v0.9의 한계와 다음 버전(v1.0) 할 일

지금은 **"1등 콘셉트가 실제로 재미있는지 증명하는 프로토타입"**입니다. 우승용 완성판까지 남은 것:

1. **콘텐츠 확장** — 공포의 형상 6→12종, 밤 3→5밤 (설화 후반부의 **소도둑** 밤: 도둑이 호랑이 등에 타는 장면, **곰** 밤: 곰이 "곶감은 사람일 뿐"이라며 오다가 혼나는 장면), 밤마다 다른 배경(눈·비·새벽).
2. **"내가 곶감이다" 웹캠 모드(선택)** — MediaPipe Pose(무료·브라우저 내 실행·영상 전송 없음)로 두 팔을 번쩍 들면 `GOTGAM!`이 나가는 모드. AI 기법 점수에 강력(선택 모드로 두고 기본은 버튼).
3. **폴리시** — 히트스톱·카메라 줌·사운드 레이어(위협/차징/해제)·모바일 가로 전체화면·접근성(색약 대비)·로딩 화면·한/영 언어 전환.
4. **공유 카드** — 결과 화면을 PNG로 저장("나 호랑이 12번 울렸다") — 바이럴용.
5. **실기기 QA** — Windows Chrome/Edge, macOS Safari, iOS/Android, 시크릿 창.
6. **케이스 스터디 영상**(2분) — `downloads/runway_gaming_2027/02_케이스스터디_2분_스토리보드.md`.
7. **제출** — 2027-04-04(일)까지 여유 있게 제출 (마감 2027-04-06 00:59:59 KST). **제출은 사용자 확인 후에만.**

---

## 7. 라이선스·출처

- 코드: 이 프로젝트 전용으로 새로 작성 (외부 라이브러리 0개, Canvas 2D + WebAudio).
- 이미지: 이 세션에서 AI 이미지 생성 도구로 생성 (프롬프트는 기획안 부록). 실존 인물·브랜드·타사 캐릭터 없음.
- 음악·음성: 이 세션에서 AI 음악·음성 생성 도구로 생성.
- 폰트: Google Fonts — Black Han Sans, Bangers, Jua, Gowun Batang, Nanum Pen Script (SIL OFL).
- 설화: 〈호랑이와 곶감〉 — 전승 민담(퍼블릭 도메인). 참고: 한국민족문화대백과사전 `https://encykorea.aks.ac.kr/Article/E0063735`, 한국민속대백과사전 `https://folkency.nfm.go.kr/topic/detail/10341`.
- 웹 폰트 CDN이 막힌 환경에서도 시스템 폰트로 대체되어 동작합니다(모양은 조금 달라짐).
