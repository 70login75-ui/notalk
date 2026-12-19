# 노톡 NoTalk (v0.3)

연락하지 않는 용기를 돕는 한국어·영어 듀얼 지원 독립 PWA입니다. 서버·계정·결제 연동 없이 100% 브라우저 `localStorage`에서만 동작합니다.

- **노컨택 카운터(홈)**: 마지막 연락 일시 설정 → 실시간 일·시·분·초 카운트업, 마일스톤(1·3·7·14·30·60·90일) 진행바·배지, 최근 기록
- **홈 아바타**: 사용자가 고른 3번 일러스트(초승달과 웅크린 인물, `notalk-avatar-v2-3.png`)를 배경 제거·크롭 후 WebP data URL로 단독 HTML에 내장
- **가짜 톡방**: 카카오톡 · iMessage · WhatsApp · 인스타 DM 테마, 상대 이름/상태, 로컬 전송(절대 외부 전송 없음), 무료 하루 10통 한도 → Pro 업그레이드 안내 모달(실제 결제 없음)
- **2AM SOS 패닉 룸**: 4초 들숨/6초 날숨 호흡 가이드, '헤어진 이유 / Red Flags' 카드, 10분 버티기 타이머
- **감정 체크인 & 비밀 금고**: 6단계 기분·충동 강도, 일기, 7일/30일 감정 차트, PIN 잠금(4자리 데모)
- **관리자 모드**: Pro 부여/해제, 샘플 데이터 채우기·초기화, 무료 한도 설정, 회원 목록
- **언어**: 한국어(월 4,900원 표시) / English(주 $3.99 · 연 $39.99 표시) 자동 감지 + 상단 전환
- **백업**: JSON 내보내기/불러오기, 회원가입·비밀번호 변경·계정 삭제

실행 주소: https://70login75-ui.github.io/notalk/

PWA: `manifest.webmanifest` + `sw.js`(네트워크 우선, 오프라인 시 캐시) + 3번 마스코트 아이콘(`icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — 따뜻한 블러시 배경 `#FFF8F7→#FBEAE9`에 초승달+웅크린 인물을 가운데 정렬, 마스케어블 80% 안전권 안에 배치). 상단 헤더 로고(`.brand-mark`)와 파비콘도 같은 마스코트 아이콘 버전(96px WebP/64px PNG data URI)으로 통일. 소스는 `apps/notalk/src/`(style.css · avatar.js · app1~3.js · shell.html)를 `apps/notalk/build.py`로 합쳐 `apps/notalk/index.html`을 만듭니다.
