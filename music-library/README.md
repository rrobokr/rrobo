# 🎵 스타의 음악창고

직접 만든 음악을 한곳에 모아 두는 라이브러리입니다. 곡은 `tracks/` 폴더에 트랙 번호 순서로 저장합니다.
모든 곡은 특정 아티스트나 기존 곡을 참조하지 않은 순수 창작곡입니다.

## 곡 목록

| 트랙 | 제목 | 장르 / 분위기 | 길이 | 파일 | 생성일 |
|:---:|---|---|---|---|---|
| 001 | Winter Night Lo-Fi | Lo-Fi Hip-Hop / Instrumental | 2분 59초 (179초) | [001-winter-night-lofi.mp3](tracks/001-winter-night-lofi.mp3) | 2026-12-16 |
| 002 | 새벽 창가의 빗소리 | Lo-Fi Piano / 새벽 빗소리, 잔잔한 피아노 연주 | 2분 27초 (147초) | [002-rain-on-the-window-3am.mp3](tracks/002-rain-on-the-window-3am.mp3) | 2026-12-17 |
| 003 | 아침 카페 보사노바 | Bossa Nova / 따뜻한 모닝 카페, 어쿠스틱 기타 연주 | 2분 31초 (151초) | [003-morning-cafe-bossa.mp3](tracks/003-morning-cafe-bossa.mp3) | 2026-12-17 |
| 004 | 흘러가는 밤하늘 | Ambient / 몽환적인 밤하늘, 신스 패드 연주 | 2분 36초 (156초) | [004-drifting-sky.mp3](tracks/004-drifting-sky.mp3) | 2026-12-17 |
| 005 | 네온 주말 드라이브 | City Pop / 경쾌한 주말 드라이브 연주 | 2분 32초 (152초) | [005-neon-weekend-drive.mp3](tracks/005-neon-weekend-drive.mp3) | 2026-12-17 |
| 006 | 고요한 집중 | Classical Piano Solo / 차분한 집중용 피아노 연주 | 2분 39초 (159초) | [006-quiet-focus-piano.mp3](tracks/006-quiet-focus-piano.mp3) | 2026-12-17 |
| 007 | 자정 이후의 코너 | Jazz Trio / 재즈 바, 색소폰·콘트라베이스 연주 | 2분 30초 (150초) | [007-after-hours-corner.mp3](tracks/007-after-hours-corner.mp3) | 2026-12-17 |
| 008 | 십이월의 벽난로 | Acoustic Folk / 겨울 벽난로 앞 포크 기타 연주 | 2분 21초 (141초) | [008-fireplace-in-december.mp3](tracks/008-fireplace-in-december.mp3) | 2026-12-17 |
| 009 | 새벽 네 시의 편지 | Ballad / 한국어 여성 보컬, 잔잔한 새벽 감성 | 2분 36초 (156초) | [009-letter-at-four-am.mp3](tracks/009-letter-at-four-am.mp3) | 2026-12-17 |
| 010 | 아침의 발걸음 | Indie Pop / 한국어 남성 보컬, 밝은 출근길 | 3분 00초 (180초) | [010-morning-step-indie-pop.mp3](tracks/010-morning-step-indie-pop.mp3) | 2026-12-17 |
| 011 | 깊은 밤의 숨 | Ambient / 수면·명상용, 미니멀 첼로와 앰비언트 패드 | 2분 25초 (145초) | [011-deep-night-breath.mp3](tracks/011-deep-night-breath.mp3) | 2026-12-17 |

## 폴더 구조

```
music-library/
├── README.md
└── tracks/
    ├── 001-winter-night-lofi.mp3
    ├── 002-rain-on-the-window-3am.mp3
    ├── 003-morning-cafe-bossa.mp3
    ├── 004-drifting-sky.mp3
    ├── 005-neon-weekend-drive.mp3
    ├── 006-quiet-focus-piano.mp3
    ├── 007-after-hours-corner.mp3
    ├── 008-fireplace-in-december.mp3
    ├── 009-letter-at-four-am.mp3
    ├── 010-morning-step-indie-pop.mp3
    └── 011-deep-night-breath.mp3
```

## 파일 이름 규칙

`{트랙 번호 3자리}-{곡 제목(영문 요약, 소문자, 하이픈)}.mp3` — 예: `002-rain-on-the-window-3am.mp3`
