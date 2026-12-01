# 일상 AI 연구소

실생활에서 바로 쓰는 ChatGPT·AI 활용 가이드 — 실생활 ChatGPT·AI 활용과 도구 비교 블로그.

- 사이트: https://hrhwabba.github.io/ai-blog/
- 예정 도메인: https://ai.hrhw-lv.com
- 정적 사이트: 순수 HTML/CSS (Jekyll 미사용, `.nojekyll` 포함)

## 구조

```
index.html                  홈
posts/index.html            글 목록
posts/*.html                개별 글 (본문·표·체크리스트·FAQ)
about.html                  블로그 소개
privacy.html                개인정보처리방침 (AdSense 정책 대응)
ads.txt                     AdSense 승인 확인용
robots.txt / sitemap.xml    검색엔진 수집
assets/style.css            공통 스타일 (라이트/다크 모드)
assets/favicon.svg          파비콘
```

## 애드센스

- 모든 페이지 `<head>`에 `google-adsense-account` 메타 태그와 `adsbygoogle.js` 스크립트가 들어 있습니다.
- 광고 슬롯은 본문 상단·중단·하단 3곳입니다. `data-ad-slot` 값은 임시 번호이므로
  AdSense에서 광고 단위를 만든 뒤 실제 슬롯 ID로 바꿔 주세요.
  - 상단 `1111111111`, 중단 `2222222222`, 하단 `3333333333`
- `ads.txt`에는 승인된 판매자 정보가 들어 있습니다.

## 도메인 연결

1. 저장소 루트에 `CNAME` 파일을 만들고 `ai.hrhw-lv.com`을 한 줄 적습니다.
2. DNS에서 `ai` 서브도메인을 `hrhwabba.github.io`로 CNAME 연결합니다.
3. GitHub 저장소 Settings → Pages에서 Custom domain을 등록하고 HTTPS를 켭니다.
4. 아래 두 곳의 `https://hrhwabba.github.io/ai-blog/`를 `https://ai.hrhw-lv.com/`로 바꿉니다.
   - 모든 HTML의 `<link rel="canonical">`, Open Graph `og:url`
   - `sitemap.xml`, `robots.txt`
   (일괄 치환: `grep -rl "hrhwabba.github.io/ai-blog" . | xargs sed -i '' 's|https://hrhwabba.github.io/ai-blog/|https://ai.hrhw-lv.com/|g'`)

## 글 추가

`posts/`에 HTML 파일을 추가하고, `posts/index.html`·`index.html`·`sitemap.xml`에 링크를 추가합니다.
글 상단에는 요약 박스, 목차, 본문(표·체크리스트), FAQ를 넣는 형식을 유지합니다.

## 면책

이 블로그의 글은 일반 정보이며, AI 서비스의 요금과 기능은 사업자 정책에 따라 바뀝니다.
