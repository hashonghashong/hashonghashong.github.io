# 하숑하숑 무료 클릭 추적 링크

파주 단독 대관 키즈카페 **하숑하숑**(네이버 플레이스 `1268929867`)의 인스타그램·스레드 공유 링크를
**중간 화면 0초**로 네이버 예약 탭에 연결하고, 클릭 수를 무료 **GoatCounter**로 집계하는 정적 페이지입니다.

| 주소 | GoatCounter 이벤트 | 용도 |
| --- | --- | --- |
| `https://hashonghashong.github.io/ig/` | `hashong-ig-click` | 인스타그램 캡션·프로필용 |
| `https://hashonghashong.github.io/th/` | `hashong-th-click` | 스레드 첫 답글용 |
| `https://hashonghashong.github.io/` (그 외 경로) | `hashong-home-click` | 직접 접속·기타 |

- 목적지: `https://m.place.naver.com/place/1268929867/ticket` (네이버 예약 탭)
- 동작: 페이지를 열면 GoatCounter 이벤트를 `navigator.sendBeacon`(안 되면 `fetch keepalive`)으로 보낸 뒤
  150ms 안에 `location.replace`로 이동합니다. 스크립트가 막혀 있으면 `<meta http-equiv="refresh">`(1초)로 이동합니다.
- 통계 대시보드: `https://hashong.goatcounter.com/` (GoatCounter 계정 `honeytem`에 추가한 별도 사이트 `hashong`, 로그인 필요)
- 개인 계정 아이디는 URL·커밋 어디에도 노출되지 않습니다. 커밋 작성자: `하숑하숑 <hashonghashong@users.noreply.github.com>`

각 페이지의 이벤트 이름·제목은 해당 `index.html`의 `EVENT`·`TITLE` 변수에서 바꿀 수 있습니다.
