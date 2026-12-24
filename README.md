# 안지희 · 강의 섭외 안내 페이지

기업 HR · 지자체·평생학습관 · 교육기관 담당자를 위한 **AI 업무혁신 · AX 실무 강사 안지희** 강의 섭외용 단일 페이지입니다.

- **운영 주소**: https://ahnjihee-lecture.vercel.app/
- **백업(미러)**: https://cleoahn.github.io/ahnjihee-lecture/
- 파일: `index.html` (CSS 내장) · `profile.jpg` (히어로 프로필 사진) · `og-image-v2.png` (카카오톡·SNS 공유 미리보기, 현재) · `robots.txt` · `sitemap.xml` · `llms.txt`
- 화면에는 보이지 않고 **인쇄·PDF 출력에만 적용되는 인쇄용 스타일**이 함께 들어 있습니다. 브라우저에서 인쇄(Ctrl+P)하면 A4 안내서 4쪽으로 출력됩니다.

## 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 본문 (히어로·차별점 · 2트랙 커리큘럼 · 기업 AX 3단계 · 대표 과정 · AX 사례 · 실적·경력 · FAQ · 문의) |
| `coaching-1226.html` | 2026.12.26(토) 수내도서관 「코칭 체험 모임」 모바일 안내서 (유인물 QR 연결 · 모임 후 1:1 코칭 신청 폼 링크 포함) → https://ahnjihee-lecture.vercel.app/coaching-1226.html |
| `coaching-1226-today.html` | 같은 모임의 **당일 현장용 B버전 (연말 에디션)** — 04 오늘의 3시간: My 2026 Album(자기소개 &amp; 라포) → 2인 질문 체험(코치 역할 예시 질문 3단계) → My Next Album(앨범 제목·타이틀곡·피처링·한마디) &amp; 관찰 나눔 + 미리 읽어 볼 글. 유료 코칭·가격·계약서 안내 없음. `noindex, nofollow`, 유인물 QR·현장 공개용 → https://ahnjihee-lecture.vercel.app/coaching-1226-today.html |
| (참고) `coaching-1226.html`은 **사전 발송용 A버전** — 01~03 + 미리 읽어 볼 글만 수록 |
| `profile.jpg` | 히어로 프로필 사진 (900×1350, JPEG q88, 약 245KB) |
| `doodle-think.png` · `doodle-talk.png` | B버전 히어로·STEP 2에 쓰는 오리지널 손그림 두들 일러스트 (투명 PNG · 버건디 라인). 원본·색상별 변형은 `work/coaching-1226-build/doodle_*.png` |
| `og-coaching-1226.png` · `og-coaching-1226-today.png` | 12/26 코칭 모임 A·B 전용 OG 썸네일 (1200×630). A는 `coaching-1226.html`, B는 `coaching-1226-today.html`의 `og:image` |
| `og-image-v2.png` | 카카오톡·SNS·네이버 블로그 링크 공유 미리보기 이미지 (1200×630, PNG, 약 188KB). 흰 배경 · 코랄 포인트 · 오른쪽 프로필 사진. 이름·직함·핵심 문구·사진을 모두 가운데 630×630 정방형 안전 영역(x 308~892, y 92~556) 안에 배치해, 네이버 블로그 카드가 좌우를 좁게 크롭해도 잘리지 않습니다. 좌우 240px 이상은 완전한 여백 |
| `og-image.jpg` | 이전 OG 이미지 (1200×630, JPEG q92, 약 75KB). 좁게 크롭될 때 왼쪽 글자가 잘려 `og-image-v2.png`로 교체, 기존 캐시·링크 대비용으로 보관 |
| `robots.txt` | 검색엔진·AI 봇(Googlebot·Yeti·GPTBot·OAI-SearchBot·ChatGPT-User·ClaudeBot·PerplexityBot) 전체 허용 |
| `sitemap.xml` | 대표 URL 1개 + 대표 이미지 |
| `llms.txt` | AI 검색엔진이 인용할 수 있는 요약(전문 분야·2트랙·실적·출강 기관·문의·FAQ) |

`index.html`에는 `Person` **·** `FAQPage` JSON-LD가 들어 있고, FAQ 4문항은 본문 `#faq` 문장과 완전히 같습니다. FAQ 문장을 고칠 때는 본문과 JSON-LD 두 곳을 함께 고쳐 주세요.

## 수정 방법

> 2026-12-11 AX 고도화(3단계 상품·AX 사례·경력 연도 정정) 이후로는 `index.html`을 직접 수정합니다. 아래 `build.py`는 최초 배포본 생성용이며, 실행하면 직접 수정본을 덮어쓰지 않도록 막아 두었습니다.

- 색: `:root` 변수 (`--acc` 코랄, `--ink` 차콜 등)
- 내용: 각 `<section>` 안의 글자
- 사진: `profile.jpg`를 같은 이름으로 바꿔 올리면 됩니다 (2:3 세로 비율 권장).
- 인쇄용: `@media print` 블록

## 링크 공유 미리보기(OG 이미지)

- `index.html`의 `<head>`에 `og:*`·`twitter:*` 태그가 들어 있습니다. `og:image`·`twitter:image`는 `https://ahnjihee-lecture.vercel.app/og-image-v2.png`(절대 URL, 1200×630 PNG).
- 이미지 다시 만들기: `LD_LIBRARY_PATH=/workspace/.tmplibs/root/usr/lib/x86_64-linux-gnu python3 make_og_v2.py`
  - `make_og_v2.py`가 `og-image-v2.src.html`(1200×630 HTML, Pretendard 글꼴, `profile.jpg`)을 만들어 2배 해상도로 렌더링한 뒤 1200×630 `og-image-v2.png`(및 `og-image-v2.jpg`, 검수용 크롭 `check-*.png`)로 저장합니다.
  - 레이아웃 안전 영역: 가운데 630×630 정방형(x 285~915) → 내용은 x 308~892, y 92~556 안쪽. 좌우 240px 이상은 여백.
- 문구·사진을 바꾸면 `make_og_v2.py` 안의 HTML을 고치고 다시 실행한 뒤 커밋·푸시합니다.
- 카카오톡은 공유 미리보기를 한 번 캐시하므로, 이미지·문구를 바꾼 뒤에는 카카오 Developers의 [캐시 삭제 도구](https://developers.kakao.com/tool/clear/og)에서 `https://ahnjihee-lecture.vercel.app/`를 정리해야 새 미리보기가 보입니다.

## 다시 빌드하기

원본은 `downloads/안지희_강의섭외_웹페이지.html`(사진 base64 내장 단일 파일)이고, 배포본은 여기서 생성합니다.

```
python3 build.py        # 원본 + 인쇄용 CSS → index.html
python3 render.py       # 데스크톱 1200·모바일 390 스크린샷 + 넘칭 진단 + preview.pdf
python3 pdf_build.py    # downloads/안지희_강의섭외_안내서.pdf (A4 4쪽, 페이지 번호 포함)
```

- 이 샌드박스에는 Chromium 실행에 필요한 시스템 라이브러리가 없어서, `/workspace/.tmplibs/root/usr/lib/x86_64-linux-gnu`를 `LD_LIBRARY_PATH`로 지정해야 합니다.
  예: `LD_LIBRARY_PATH=/workspace/.tmplibs/root/usr/lib/x86_64-linux-gnu python3 pdf_build.py`

## 문의

cleoahn33@gmail.com · https://blog.naver.com/cleoahn
