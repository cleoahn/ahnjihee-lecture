# 안지희 · 강의 섭외 안내 페이지

기업 HR · 지자체·평생학습관 · 교육기관 담당자를 위한 **AI 업무혁신 · AX 실무 강사 안지희** 강의 섭외용 단일 페이지입니다.

- **운영 주소**: https://ahnjihee-lecture.vercel.app/
- **백업(미러)**: https://cleoahn.github.io/ahnjihee-lecture/
- 파일: `index.html` (CSS 내장) · `profile.jpg` (히어로 프로필 사진) · `robots.txt` · `sitemap.xml` · `llms.txt`
- 화면에는 보이지 않고 **인쇄·PDF 출력에만 적용되는 인쇄용 스타일**이 함께 들어 있습니다. 브라우저에서 인쇄(Ctrl+P)하면 A4 안내서 4쪽으로 출력됩니다.

## 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 페이지 본문 (히어로 프로필 사진 · 2트랙 커리큘럼 · 실적 · FAQ · 문의) |
| `profile.jpg` | 히어로 프로필 사진 (900×1350, JPEG q88, 약 245KB) |
| `robots.txt` | 검색엔진·AI 봇(Googlebot·Yeti·GPTBot·OAI-SearchBot·ChatGPT-User·ClaudeBot·PerplexityBot) 전체 허용 |
| `sitemap.xml` | 대표 URL 1개 + 대표 이미지 |
| `llms.txt` | AI 검색엔진이 인용할 수 있는 요약(전문 분야·2트랙·실적·출강 기관·문의·FAQ) |

`index.html`에는 `Person` **·** `FAQPage` JSON-LD가 들어 있고, FAQ 4문항은 본문 `#faq` 문장과 완전히 같습니다. FAQ 문장을 고칠 때는 본문과 JSON-LD 두 곳을 함께 고쳐 주세요.

## 수정 방법

- 색: `:root` 변수 (`--acc` 코랄, `--ink` 차콜 등)
- 내용: 각 `<section>` 안의 글자
- 사진: `profile.jpg`를 같은 이름으로 바꿔 올리면 됩니다 (2:3 세로 비율 권장).
- 인쇄용: `@media print` 블록

## 문의

cleoahn33@gmail.com · https://blog.naver.com/cleoahn
