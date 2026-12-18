# HTHT에듀랩 학습 포털

High Tech. High Touch. — 직접 해 보며 배우는 HTHT에듀랩 학습 포털입니다.

## 폴더 구성
```
htht-edulab/
├─ index.html          ← 포털 첫 화면 (메뉴)
├─ typing/
│  └─ index.html       ← 디지털 기초: 타자연습
├─ ai/
│  └─ index.html       ← AI·데이터: AI 놀이터
└─ README.md
```

## 타자연습 기능
- 한글(두벌식) / 영어 전환
- 1단계 자리 연습(기본 자리 → 검지 늘이기 → 윗자리 → 아랫자리 → Shift 자리 → 전체 복습)
- 2단계 낱말 연습(20개), 3단계 짧은 글 연습(10문장), 4단계 긴 글 연습(3편)
- 다음에 누를 글쇠와 손가락을 화상 키보드에 표시
- 타수(타/분), 정확도, 경과 시간, 자주 틀린 글자 결과 보기
- 최고 기록은 그 컴퓨터의 브라우저에만 저장 (개인정보 수집 없음)

## GitHub Pages 올리는 방법
1. https://github.com/new 에서 저장소 이름을 `htht-edulab`으로 만들기 (Public)
2. 저장소 화면에서 **Add file → Upload files** 를 누르고 `index.html`, `README.md`, `typing` 폴더를 통째로 끌어다 놓기 → **Commit changes**
3. **Settings → Pages** 에서 Branch를 `main` / `(root)` 로 고르고 **Save**
4. 1~2분 뒤 `https://o0rose0o.github.io/htht-edulab/` 에서 확인

## AI 놀이터 게임
- ✊ 가위바위보 독심술 (패턴 예측): 내 손 순서를 보고 다음 손을 예측하는 AI
- ⭕ 틱택토 대결 (탐색): 쉬움·보통·어려움, 어려움은 모든 경우의 수를 계산
- 💎 보물 찾는 로봇 (강화학습): 상과 벌로 길을 배우는 로봇
- 🍎 과일 분류 AI (지도학습): 학생이 붙인 이름표로 배우는 최근접 이웃 분류
- 주소 뒤에 `#rps`, `#ttt`, `#robot`, `#fruit`를 붙이면 그 게임이 바로 열려요.

## 연습 문장 바꾸기
`typing/index.html` 안의 `DATA` 부분(낱말 `words`, 짧은 글 `sentences`, 긴 글 `longTexts`)을 고치면 됩니다.
