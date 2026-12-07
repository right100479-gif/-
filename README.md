# 말씀 마라톤 & 찬양 자막 자동화

이 저장소에는 서로 다른 두 프로젝트가 들어 있습니다.

## 1. ⚡ WORD RUNNERS : 말씀 마라톤

90일 성경통독을 게임처럼 진행하는 웹 앱입니다. 화면에 나온 구절을 마이크에 소리 내어 읽으면 음성인식(ko-KR)으로 일치율을 재고, 70%를 넘기면 **STAGE CLEAR**가 되면서 러너 캐릭터가 트랙을 달립니다. 콤보와 쉴드 상점 UI가 있습니다.

- **바로 실행:** <https://right100479-gif.github.io/-/>
- 파일: [`index.html`](index.html) (한 파일짜리 웹 앱, 빌드 없음)
- 실행 환경: 마이크가 있는 크롬/엣지 브라우저 (음성인식은 웹 표준 SpeechRecognition 사용)
- 현재 상태: 90일 중 1~3일차 예시 구절만 들어 있는 **프로토타입**입니다. 본문을 더 채우기 전에, 성경 본문을 공개 페이지에 싣는 것은 대한성서공회 저작권 확인이 필요합니다.
- 예전 링크 `https://right100479-gif.github.io/-/index`도 그대로 열립니다. (파일 이름을 `index.html`로 바꿔 루트 주소도 함께 살렸습니다.)

## 2. 🎵 찬양 가사 자동 싱크 (Worship Lyrics Auto)

예배 찬양의 가사 자막을 VEGAS Pro 21용으로 자동 생성하는 Windows 프로그램입니다. 곡마다 손으로 마커를 찍지 않고, 음악 파일 + 정확한 가사 TXT만 넣으면 자막 타이밍을 계산합니다.

| 폴더 | 내용 |
| --- | --- |
| [`worship-lyrics-auto-v5/`](worship-lyrics-auto-v5/) | **현재 버전 (5.3).** MMS-300M 다국어 음향 모델 + 전곡 CTC Viterbi 강제정렬. 여기서 시작하세요. |
| [`worship-lyrics-auto-v4/`](worship-lyrics-auto-v4/) | 이전 버전 (4.x). Demucs + WhisperX 구간 추정 + wav2vec2 CTC. 기록 보관용. |

- 설치: `worship-lyrics-auto-v5/INSTALL_V5.bat` 실행 → 바탕화면의 **찬양 자막 자동생성** 실행
- 출력: VEGAS 24/30fps Time & Frames TXT, SRT, CSV 리포트, MMS JSON
- 패치 이력: [`worship-lyrics-auto-v5/CHANGELOG.md`](worship-lyrics-auto-v5/CHANGELOG.md)
- 주의: 기본 정렬 모델은 **CC BY-NC 4.0(비상업)** 조건이 있습니다. 수익화/상업 제작에 쓰려면 모델 교체가 필요합니다. (`worship-lyrics-auto-v5/THIRD_PARTY_NOTES.md`)

## 저장소 주소에 대해

저장소 이름이 `-`(하이픈 하나)이라 웹 주소가 `https://right100479-gif.github.io/-/` 형태입니다. 주소를 바꾸려면 저장소 이름을 바꿔야 하고, 그러면 기존 링크가 모두 끊깁니다. 필요할 때 따로 결정할 사항으로 남겨 둡니다.
