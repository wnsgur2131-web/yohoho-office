# 요호호 비서실 — 현황판

휴대폰 홈 화면에 앱처럼 추가해서 쓰는 **요호호 비서실 대시보드**입니다.
`index.html` 하나만 열어도 그대로 동작하고, 같은 폴더의 `data.json`만 갈아 끼우면 현황이 바뀝니다.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 화면 전체(HTML·CSS·JS 한 파일). `data.json`을 읽어 렌더링하고, 못 읽으면 내장 사본으로 표시 |
| `data.json` | **현황 데이터 원본.** 수치·카드 내용·링크는 전부 여기서 고칩니다 |
| `manifest.json` | 홈 화면 추가(PWA) 설정 — 이름, 분홍 테마(`#F472B6`), 아이콘 |
| `sw.js` | 오프라인에서도 열리게 하는 서비스 워커 (`data.json`은 항상 최신 우선) |
| `yohoho-desk.png` | 히어로 일러스트 (생성 이미지) |
| `icon-192.png` · `icon-512.png` · `icon-maskable-512.png` · `icon-180.png` | 앱 아이콘 |

## data.json 고치는 법

```json
{
  "service": { "date": "2026-12-01", "updatedAt": "2026-12-01 20:23" },
  "channels": [
    {
      "id": "threads",
      "emoji": "🧵",
      "name": "스레드",
      "handle": "dade.1004",
      "accent": "#D6408A",
      "tint": "#FDE9F2",
      "edge": "#F7D5E5",
      "status": "오전 4건 · 오후 3건 게시 완료",
      "published": [ { "time": "18:02", "title": "…", "note": "…", "url": "https://…" } ],
      "extras":    [ { "time": "18:10", "title": "소통 작업", "note": "…" } ],
      "pending":   [ { "time": "20:40", "kind": "check", "title": "광고 효율 점검", "note": "…" } ],
      "held":      []
    }
  ]
}
```

- `published` 발행한 글, `extras` 세팅·수정 같은 진행 작업, `pending` 대기(점검), `held` 보류·확인 필요.
- `pending[].kind`가 `"check"`면 KPI의 **저녁 점검 대기**에, `"user"`면 카드 배지의 **대기**에 잡힙니다.
- 아래 KPI는 손으로 적지 않습니다. 채널 수 · 발행 건수 · 점검 대기 · 보류를 `data.json`에서 세어 자동으로 표시합니다.
- 말풍선 문구는 `bubble.template` / `bubble.templateDone`에서 `{published}`, `{check}`를 채워 만듭니다.
- 카드 색은 채널마다 `accent`(진한 색)·`tint`(배경)·`edge`(테두리)로 지정합니다.

## 휴대폰에 앱처럼 추가하기

GitHub에 올리고 Netlify 등에 연결한 뒤, 휴대폰 브라우저로 주소를 열고 **공유 → 홈 화면에 추가**를 누르면
주소창 없는 앱 화면(standalone)으로 뜹니다. `file://`로 열면 서비스 워커는 등록되지 않지만 화면은 그대로 보입니다.

## 디자인 기준

- 크림 배경 · 분홍 포인트(`#F472B6`) · 둥근 카드, 모바일 2열 그리드
- 채널 카드의 `상세 보기 →`를 누르면 발행 시간·제목·링크·메모가 담긴 시트가 아래에서 올라옵니다
