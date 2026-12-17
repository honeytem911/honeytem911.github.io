# HONEYTEM

영상에서 소개한 생활 아이템을 모아 둔 **꿀템 쇼룸**과, 매일의 기록을 남기는 **게시판**, 그리고 짧은 **웹소설 연재 채널 미르토리**를 한곳에 모은 정적 사이트입니다. GitHub Pages로 서비스합니다.

- 쇼룸 — https://honeytem911.github.io/
- 심리·성향 테스트 — https://honeytem911.github.io/tests.html
- 게시판 (AI·경제 · IT · 교육·유보통합 · 부산 유아교육 · 사회이슈 · 웹소설) — https://honeytem911.github.io/posts/
- Mireu Studio 도안 라인업 (Gumroad 20종 · Etsy 11종) — https://honeytem911.github.io/posts/2026-12-16-mireu-studio-lineup.html

## 무엇이 있나

| 페이지 | 내용 |
| --- | --- |
| `index.html` | 사진 중심 2열 쇼룸. 아이템 31개를 번호·카테고리·가격대로 찾아보는 화면 |
| `tests.html` | 토끼·고양이 캐릭터로 보는 심리·성향 테스트 6종. 결과 저장 없이 브라우저에서만 동작 |
| `posts/index.html` | 게시판 목차. AI·경제 · IT · 교육·유보통합 · 부산 유아교육 · 사회이슈 + 웹소설 |
| `posts/*.html` | 카테고리별 아침 글과 웹소설 회차. 각 글은 티스토리·포스타입에 그대로 붙여넣을 수 있는 원고 복사 버튼을 제공 |

### 웹소설 · 미르토리 (4편 8화)

| 작품 | 장르 | 1화 | 2화 |
| --- | --- | --- | --- |
| 그녀의 두 번째 밤 | 현대 로맨스 · 복수 | `posts/novel-01-01.html` | `posts/novel-01-02.html` |
| 붉은 비단 아래 | 동양풍 · 궁중 · 회귀 | `posts/novel-02-01.html` | `posts/novel-02-02.html` |
| 마지막 서명 | 재벌 · 계약 · 후회 | `posts/novel-03-01.html` | `posts/novel-03-02.html` |
| 다이어트 일기 | 다이어트 · 인생역전 | `posts/novel-04-01.html` | `posts/novel-04-02.html` |

회차 제목은 `작품명 — N화` 형식으로만 표기합니다. 회차 부제목은 결말의 방향을 미리 드러내지 않도록 비워 둡니다. 포스타입 채널(미르토리)에 올리는 제목도 같습니다.

## 구조

```
index.html            쇼룸
tests.html            심리 테스트
favicon.svg           사이트 아이콘
apple-touch-icon.png  iOS 홈 화면 아이콘
img/og-cover.png      공유 미리보기 이미지 (1200×630)
img/coupang-sprite.webp  쇼룸 상품 사진 스프라이트 (6×6, 타일 320px)
posts/                게시판 · 웹소설
robots.txt / sitemap.xml
```

빌드 도구는 쓰지 않습니다. HTML·CSS·JS를 직접 고쳐 커밋하면 GitHub Pages(`main` 브랜치, 루트)가 그대로 배포합니다. CDN 캐시가 `max-age=600`이라 수정 후 최대 10분 정도 이전 파일이 보일 수 있습니다.

## 고칠 때

- **쇼룸 카드** — `<a class="card" data-ep="N" data-tags="…" data-search="…">` 안의 `<span class="ph" style="background-position:X% Y%">`가 스프라이트에서 사진 한 장을 잘라 보여 줍니다. 타일 위치는 `열*20%`, `행*20%`, `background-size:600% 600%` 규칙을 따릅니다. 상품을 추가하면 `img/coupang-sprite.webp`를 같은 규격으로 다시 만들어 주세요.
- **검색** — `data-search`에 번호·브랜드·키워드를 넣어 두면 상단 검색창이 그대로 찾아 줍니다. 숫자만 입력하면 `data-ep`로 그 편만 걸러 집니다.
- **웹소설 회차** — `<title>`, `<meta name="description">`, `og:title`, `<h1 class="series">`, `<h1 class="ep">`, 페이저, 같은 시리즈 목록, 그리고 `#src`(복사용 원고)의 첫 줄까지 같은 제목으로 맞춰 주세요.
- **공유 미리보기** — 모든 페이지의 `og:image`·`twitter:image`는 `img/og-cover.png`를 가리킵니다. 표지를 바꾸면 이 파일만 교체하면 됩니다.
- **파비콘** — `favicon.svg`와 `apple-touch-icon.png`. `<head>`에 `<link rel="icon">`으로 연결되어 있습니다.

## 안내

- 쇼룸의 상품 링크에는 쿠팡 파트너스 활동의 일환으로 수수료가 발생하는 링크가 포함되어 있습니다. 가격은 확인 시점 기준이며 바뀔 수 있습니다.
- 웹소설은 모두 창작물입니다. 실존 인물·단체와 관계없습니다.
- 심리 테스트는 재미로 보는 것이며 의학적 진단이 아닙니다.

## 라이선스

사이트의 글과 이미지는 운영자에게 저작권이 있습니다. 인용할 때는 출처(링크)를 남겨 주세요.
