# 🔗 에릭의 차·생활 꿀템 모음 (숏폼 번호별 링크 허브)

숏폼(유튜브 쇼츠·틱톡·네이버 클립·스레드) 영상에 나온 제품을 **번호**로 바로 찾아 구매할 수 있는 원페이지 링크 허브입니다.

- 배포 주소: <https://eric9048.github.io/links/>
- 플랫폼: GitHub Pages (`main` 브랜치 `/` 루트)

## 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 모바일 원페이지 (검색 + 플랫폼 필터 + 번호별 행) |
| `links.json` | 상품 데이터 (`no` 내림차순으로 표시) |

`links.json`의 `items` 항목:

```json
{
  "no": 13,
  "emoji": "🧹",
  "title": "차 시트 틈 먼지, 3만 7천원으로 끝",
  "product": "클래파 무선 핸디 청소기 BVC-H10",
  "partner": "클래파",
  "platform": "쿠팡",
  "source": "쿠팡 파트너스",
  "url": "https://link.coupang.com/a/...",
  "date": "2026-12-04",
  "clip": "https://naver.me/...",
  "youtube": "https://youtube.com/shorts/...",
  "tiktok": "https://www.tiktok.com/@eric.park62/video/..."
}
```

- `platform`은 `쿠팡` 또는 `네이버` (필터 칩 값). 없으면 `source`에 '쿠팡'이 있는지로 자동 판별하고, `emoji`가 없으면 🛒로 표시됩니다.
- `url`은 클릭 시 이동할 구매 링크 (쿠팡 파트너스 / 쇼핑커넥트 단축 링크)
- 행은 `no` 내림차순(최신 번호가 위)으로 자동 정렬됩니다.

## 새 회차 추가

1. `links.json`의 `items` 맨 앞(또는 아무 위치)에 `no`가 가장 큰 새 항목을 추가합니다.
2. 커밋·푸시하면 1~2분 안에 배포 페이지에 반영됩니다.

> 이 저장소는 공개입니다. API 키·비밀번호·개인정보를 넣지 마세요.

## 딥링크

`https://eric9048.github.io/links/?no=13` 처럼 `no` 파라미터를 붙이면 해당 번호로 검색된 상태로 열립니다(영상 설명·댓글·프로필에서 바로 안내할 때 사용).
