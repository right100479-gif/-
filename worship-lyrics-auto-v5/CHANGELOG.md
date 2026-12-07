# 변경 이력 (Changelog)

## 5.3 — 모든 가사 줄에 자연스러운 post-roll (2026-10-13)

- **모든 가사 줄**이 마지막 음절에서 바로 끊기지 않고 여운을 남깁니다. (`extend_all_lyric_tails`가 모든 줄에 적용)
  - 짧은 간격(0.10초 초과 ~ 2.20초 이하): 다음 줄 시작 0.10초 전까지 유지
  - 긴 간격(2.20초 초과, 간주 등): 1.20초만 추가 유지
  - 최소 0.35초 여운 보장, 다음 가사는 침범하지 않음 (0.05초 여백)
- 마지막 가사는 곡 끝 여운까지 유지 (최소 +1.5초, 최대 +8초, 파일 길이 0.2초 전까지).
- 적용 결과(조정된 줄 수, 마지막 가사 원래/조정 시각, 곡 길이)를 로그로 보여 줍니다.
- 적용 파일: `WorshipLyricsAuto5.pyw`, `PATCH_V53_ALL_LYRIC_TAIL.bat`

## 5.2 — 마지막 가사를 곡 끝까지 (2026-10-13)

- 생성되는 CSV / SRT / VEGAS Time & Frames 출력에서 **마지막 가사 구간을 곡 끝 여운까지** 늘립니다.
- 적용 파일: `WorshipLyricsAuto5.pyw`, `PATCH_V52_FINAL_LYRIC_TAIL.bat`

## 5.1 — VEGAS 직접 가져오기 안정화 (2026-10-12 ~ 10-13)

- `Worship_Import_Auto5_1_Subtitles.cs` 추가: 이름이 겹치지 않는 5.1 전용 임포터. `*_SYNC_REPORT.csv`를 직접 읽어 VEGAS에 자막을 넣습니다.
- VEGAS 21의 **invalid track 오류** 수정 (`Project.AddVideoTrack` 사용).
- 마지막 가사를 곡 끝까지 유지하고, 최소 3초 꼬리를 보장하며 적용된 타이밍을 메시지로 표시.
- 문서 폴더가 리디렉션된 PC에서도 VEGAS 스크립트 폴더를 정확히 찾도록 설치 스크립트 수정.
- 패치 배트가 항상 GitHub의 최신 스크립트를 내려받도록 변경.
- 적용 파일: `Worship_Import_Auto5_1_Subtitles.cs`, `PATCH_V51_VEGAS_IMPORTER.bat`

## 5.0 — MMS-300M + 전곡 CTC Viterbi로 엔진 교체 (2026-10-11 ~ 10-12)

- 4.x의 WhisperX 구간 추정 / 말소리 정렬 방식을 버리고 **MMS-300M 다국어 음향 모델 + 전체 가사 CTC Viterbi 강제정렬**로 교체.
- 30초 오디오 창 + 2초 문맥으로 전곡 음소 확률맵 계산, `<star>` 상태로 전주·간주 흡수.
- 출력: VEGAS 24/30fps Time & Frames TXT, SRT, CSV 리포트, MMS JSON.
- VEGAS에 자막을 직접 넣는 임포터(`Worship_Import_Auto5_Subtitles.cs`)와 페이드 도우미(`Worship_Fade_Imported_Subtitles.cs`) 추가. (`PATCH_V50_VEGAS_IMPORTER.bat`)
- 설치: `INSTALL_V5.bat`, 요구사항: `requirements.txt`, 제3자 라이선스: `THIRD_PARTY_NOTES.md`

## 참고

- 앱 안의 버전 표기는 5.3입니다. 설치 배트와 바탕화면 바로가기 이름은 처음 만든 `Worship Lyrics Auto 5.0` 그대로 두었습니다(이미 설치한 PC에서 바로가기가 중복되지 않도록).
- 5.1 이후 패치는 `%LOCALAPPDATA%\WorshipLyricsAuto5\WorshipLyricsAuto5.pyw`만 덮어쓰므로 재설치가 필요 없습니다.
- 4.x 이력은 [`../worship-lyrics-auto-v4/README.md`](../worship-lyrics-auto-v4/README.md)를 보세요.
