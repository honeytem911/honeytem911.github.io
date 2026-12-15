# HONEYTEM GitHub Pages (honeytem911.github.io)

공개 주소
- 꿀템 쇼룸: https://honeytem911.github.io/
- 심리테스트: https://honeytem911.github.io/tests.html

계정/저장소
- GitHub 계정 `honeytem911` (intp0v0@gmail.com, 비밀번호는 vault `github.com`)
- 저장소 `honeytem911/honeytem911.github.io` (public), Pages `main` / root, Enforce HTTPS
- 이 브라우저 좌석은 읽기 전용이라 로그인이 저장되지 않는다. 다음에 고칠 때는 github.com에서 다시 로그인(vault 비밀번호) → 저장소 → `Add file → Upload files`로 해당 파일만 올리고 Commit.
- 업로드 페이지는 한 번에 한 파일만 담긴다(두 번째 파일을 고르면 앞의 선택이 바뀐다). 그래서 상품 사진은 낱개 파일 대신 **스프라이트 한 장**으로 올린다.

파일
- `index.html` — **사진 중심 2열 쇼룸** (2026-12-15 리뉴얼). 상품 31개(#01~#11), 상단 검색·번호 필터·카테고리 칩, 하단 공정위 문구.
   - 카드 한 장 = `<a class="card" data-ep="N" data-tags="…" data-search="…">` 안에 `<span class="ph" style="background-position:X% Y%">` + 번호 배지 + 짧은 이름 + 가격.
   - 메인 상품은 `class="card main"`(주황 테두리)로 표시.
   - `data-search`에 번호·브랜드·키워드를 넣어 두면 검색이 그대로 따라온다. 숫자만 입력하면 `data-ep`로 그 편만 표시.
- `img/coupang-sprite.webp` — 쿠팡 상품 사진 31장을 6×6 격자(타일 320px, 1920×1920)로 합친 스프라이트. 394KB.
   - 순서: ep01-main, ep01-sub1, ep01-sub2, ep02-main, ep02-sub1, ep02-sub2, ep03-main, ep03-sub1, ep03-sub2, ep04-main, ep04-sub1, ep04-sub2, ep05-main, ep05-sub1, ep05-sub2, ep06-main, ep06-sub2, ep07-main, ep07-sub1, ep07-sub2, ep08-main, ep08-sub1, ep08-sub2, ep09-main, ep09-sub1, ep09-sub2, ep10-main, ep10-sub1, ep10-sub2, ep11-main, ep11-sub2
   - 타일 위치 = `background-position: (열*20)% (행*20)%`, `background-size:600% 600%`.
   - 낱개 원본(640×640 webp)은 워크스페이스 `honeytem-pages/img/`에 남아 있고, 원본 jpg/png는 `tmp/honeytem-img/orig/`에 있다. 상품을 추가·교체하면 스프라이트를 다시 만들어 올린다.
- `tests.html` — 심리·성향 테스트 랩(6종). 미니앱 `mini-apps/character-quiz/index.html`을 복사해 공개용으로 두 가지만 손봄: ①앱 전용 `prompt:` 버튼(`#itemAskBtn`) CSS로 숨김 ②'새 테스트 추가 요청하기' 링크 제거, '꿀템 쇼룸 보러가기' 링크 추가.

알려진 것
- 2026-12-15 리뉴얼에서 **판매 종료/검색 불가 상품 2개를 목록에서 뺐다**: EP.6 추천템 `크리스마스 장식볼 50P`(링크가 쿠팡 홈으로 리다이렉트), EP.11 추천템 `베이스알파에센셜 아동 크리스마스 양말 5종`(쿠팡 파트너스 상품 검색에 없음). 그래서 33 → 31개.
- 가격은 2026-12-15까지 기록된 값이다. EP.4 지누스 매트리스만 새로 확인한 108,900원(정가 207,900원)을 넣었다. 쿠팡 가격은 자주 바뀌니 주기적으로 다시 볼 것.
- 상품 사진은 쿠팡 파트너스 상품 검색 결과의 상품 이미지를 640px로 받아 쓴다(뷰어에 따라 다른 색상 옵션 사진일 수 있음).
- 인스타·틱톡 프로필 '웹사이트' 링크는 웹에서 등록 불가(인스타는 앱 전용, 틱톡 개인 계정은 칸 없음).
- Pages CDN 캐시 `max-age=600` → 수정 후 최대 10분간 옛 파일이 보일 수 있다.
