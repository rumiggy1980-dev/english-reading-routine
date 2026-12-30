# 15분 영어 낭독 루틴 타이머

뇌과학 원리(짧은 휴식·재활성화, 계획 지평, 선언적 기억 → 절차적 기억)를 15분·6분 낭독 루틴으로 옮긴 무료 웹 타이머입니다.

- 바로 쓰기: https://rumiggy1980-dev.github.io/english-reading-routine/
- 단일 HTML 파일(`index.html`) 하나로 동작하며, 외부 네트워크 요청이 없습니다. 기록·메모는 브라우저의 `localStorage`에만 저장됩니다.
- 블로그 글: https://ryuayeon-ai.blogspot.com/2026/12/neuroscience-of-skilled-action-prof.html
- 유튜브 쇼츠: https://www.youtube.com/shorts/KeDCz2rmGRM

## 구성

- **15분 기본 루틴** — 준비 1분 → 집중 낭독 1분 30초 × 5 → 마이크로 휴식 20초 × 5 → 약점 다지기 3분 → 10초 휴식 → 마무리 1분 (14분 20초)
- **6분 압축 루틴** — 집중 낭독 1분 30초 × 3 + 마이크로 휴식 20초 × 3 (5분 30초)
- 오늘의 기록(최근 7일·연속 완료·누적 완료), 오늘의 메모, 소리(웹 오디오) 알림, 진동

## 참고

- 배포본은 앱용 미니앱 원본(`work/영어낭독-루틴-미니앱/index.html`)을 그대로 두고, 웹용으로만 아래 두 가지를 보정해 만든 복사본입니다.
  1. 앱 플랫폼 전용 배경 이미지(`_platform/backdrops/c2.jpg`) 참조 → 같은 색감의 CSS 그라디언트
  2. 플랫폼이 넣어 주던 아이콘 심볼(`#glyph-*`) → 문서 안의 인라인 SVG `<symbol>` 스프라이트

---

배포: GitHub Pages (main 브랜치 루트). 원본 미니앱: `work/영어낭독-루틴-미니앱/index.html` (앱 전용 배경·아이콘 참조를 웹용으로 보정한 복사본).
