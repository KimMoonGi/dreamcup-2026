# 드림컵 왕중왕전 2학년부 경기판

2026년 12월 13일(일) 신안산대학교에서 열리는 드림컵 전국 유소년 축구대회 왕중왕전 2학년부의 경기 일정·결과 공유 웹앱.

- 로그인 없이 링크만 열면 다음 경기 시간·구장·상대를 확인
- 누구나 점수(또는 승리 팀만) 입력·수정, 8강 추첨 배정, 현장 지연 시간 조정
- 저장소: Firebase Realtime Database (`dc2026` 경로), 설정은 `config.js`
- 보안 규칙: `database.rules.json` 내용을 Firebase 콘솔 > Realtime Database > 규칙에 붙여넣기
- 배포: GitHub Pages (main 브랜치 루트)
