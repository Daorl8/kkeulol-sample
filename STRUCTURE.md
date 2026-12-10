# STRUCTURE · kkeulol-sample

```
kkeulol-sample/
├─ index.html                 단일 파일 (CSS · JS 인라인)
├─ wrangler.toml              name = kkeulol-sample → kkeulol-sample.lgt3232.workers.dev
├─ .assetsignore              img/ · _old/ · 문서 · index_*.html · _deploy 배포 제외
├─ kk-pretendard-v01.woff2    본문 (Pretendard 400–700 · 쓰는 한글 + 라틴 전체 · R-99)
├─ kk-italiana-v01.woff2      영문 제목 · 로고 글자 (Italiana · 라틴만)
├─ kk-mark-w-v01.png / kk-mark-g-v01.png   K/O 모노그램 흰색(히어로) · 세이지(헤더 · 푸터)
├─ kk-owner.webp              히어로 대표원장 사진 (4:5)
├─ kk-shelf.webp · kk-table.webp           01 About 사진 2장
├─ kk-room.webp               05 둔산본점 관리실 사진
├─ og-kk-v01.jpg · favicon-kk-v01.png
├─ img/                       원본 (배포 제외) · img/_원문.md = 원문 모음
└─ CHANGELOG.md / STRUCTURE.md (레포에 올리지 않음 · R-86)
```

## 섹션 순서
헤더(고정) → `.hero`(세이지 · 글 | 원장 사진, 모바일은 글 → 사진) → `.facts` 띠 → `#about` → `#care`(옅은 세이지 · 카드 4 · `data-tab`으로 가격 탭 열기) → `#price`(탭 5) → `#academy`(세이지) → `#branch`(누드 · 지점 탭 3 · 둔산본점 안에 지도) → 푸터(누드) + 모바일 `.quick`.

## 규칙
- 탭: `[role=tablist]`마다 따로 동작(가격 · 지점) · JS 없으면 탭 버튼 숨기고 모든 묶음 + 제목(h3) 보임 · 인쇄도 전부.
- 900 미만 헤더 --head 104(로고 줄 64 + 섹션 링크 줄) · `section[id]{scroll-margin-top}`.
- 900 미만 · 높이 700 이하: 히어로 로고 숨김 · 간격 줄임 / 높이 500 이하: 라벨 · 한글 상호 · 지점 칩 숨김 → 첫 버튼 하단 바 위.
- 연락 우선순위: 카카오채널 · 네이버 예약 · 문자(sms:) — 원문 「관리 중에는 통화가 어렵습니다 문자부탁드려요」.

## 링크
- 네이버 예약 naver.me/FlcJdSz9 · 홈케어 naver.me/FdqYy2Z6 · 카카오채널 pf.kakao.com/_PrxeQb · 네이버 지도 map.naver.com/p/entry/place/1989877459 · 인스타 @kkeulol_aesthetic · 문자 0507-1390-2643 · 신탄점 010-4444-2643
- 구글 지도 q=대전 서구 둔산중로78번길 26(주소 핀 확인)
