# THOKIM 비서실

THOKIM님 전용 비서실 대시보드의 홈 화면 앱(PWA) 빌드입니다.

- 실행: <https://benjaminpaul309-droid.github.io/thokim-office/>
- 구성: `index.html` (앱 화면), `manifest.webmanifest` (앱 이름·아이콘·전체화면 설정), `sw.js` (오프라인 캐시용 서비스 워커), `icon-192.png` / `icon-512.png` / `icon-180.png` (홈 화면 아이콘)
- 화면: **오피스 맵 · 일정 · 할일 · 다짐·메모 · 비서현황** 5개 탭
- 핵심: 오늘의 다짐(실천 체크·지난 다짐 기록) / 일정(날짜·시간·완료) / 할일(진행률·완료)
- 데이터: 입력한 내용은 기기 브라우저(localStorage, `thokim.office.v2`)에만 저장되며 서버로 보내지 않습니다.
