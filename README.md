# 일상 AI 연구소

실생활에서 바로 쓰는 ChatGPT·AI 활용법과 요금제·도구 비교를 다루는 블로그.

- 사이트: https://ai.hrhw-lv.com/
- GitHub Pages 주소: https://hrhwabba.github.io/ai-blog/ (커스텀 도메인으로 리디렉션됨)
- 정적 사이트: 순수 HTML/CSS (Jekyll 미사용, `.nojekyll` 포함)

## 구조

```
index.html                  홈
posts/index.html            글 목록
posts/*.html                개별 글 (본문·표·체크리스트·FAQ)
about.html                  블로그 소개
privacy.html                개인정보처리방침 (AdSense 정책 대응)
terms.html                  이용약관
disclaimer.html             면책 고지
contact.html                문의·정정 요청
ads.txt                     AdSense 승인 확인용
robots.txt / sitemap.xml    검색엔진 수집
assets/style.css            공통 스타일 (라이트/다크 모드)
assets/favicon.svg          파비콘
```

## 애드센스

- 모든 페이지 `<head>`에 `google-adsense-account` 메타 태그와 `adsbygoogle.js` 스크립트가 들어 있습니다.
- 광고 슬롯은 본문 상단·중단·하단 3곳이며, AdSense에 만든 디스플레이(반응형) 광고 단위와 연결되어 있습니다.
  - 상단 `blog-top` `5856028456`, 중단 `blog-mid` `2499624417`, 하단 `blog-bottom` `8635777028`
- `ads.txt`에는 승인된 판매자 정보가 들어 있습니다.

## 도메인 연결 상태

- `CNAME` 파일에 `ai.hrhw-lv.com`가 들어 있고, GitHub Pages 커스텀 도메인도 설정되어 있습니다.
- DNS: `ai.hrhw-lv.com`의 A 레코드가 GitHub Pages IP(185.199.108.153 ~ .111.153)를 가리킵니다.
- 모든 페이지의 canonical·og:url, `sitemap.xml`, `robots.txt`는 `https://ai.hrhw-lv.com/` 기준입니다.
- 저장소 Settings → Pages에서 **Enforce HTTPS**를 켜면 http 접속이 https로 넘어갑니다.

## 글 추가

`posts/`에 HTML 파일을 추가하고, `posts/index.html`·`index.html`·`sitemap.xml`에 링크를 추가합니다.
글 상단에는 요약 박스, 목차, 본문(표·체크리스트), FAQ를 넣는 형식을 유지합니다.

## 면책

이 블로그의 글은 일반 정보이며, AI 서비스의 요금과 기능은 사업자 정책에 따라 바뀝니다.
