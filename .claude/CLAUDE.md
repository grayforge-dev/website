# grayforge.app — 작업 규칙

정적 HTML 사이트(GitHub Pages). 공통 템플릿이 없으므로 아래 항목은 페이지마다 직접 넣는다.

## 새 페이지에는 반드시 분석 스크립트를 넣는다

모든 HTML 페이지는 `</body>` 바로 앞에 Cloudflare Web Analytics 스크립트를 한 줄 넣는다. 빠지면 그 페이지 방문이 집계되지 않는다.

```html
  <!-- Cloudflare Web Analytics --><script type='module' src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{"token": "f5af55d04e8f4922adb9e2283f789940"}'></script><!-- End Cloudflare Web Analytics -->
</body>
```

- 예외: 검색엔진 인증 파일(`google*.html`, `naver*.html`)에는 넣지 않는다.
- 페이지에 `Content-Security-Policy` 메타 태그가 있으면 `script-src https://static.cloudflareinsights.com; connect-src https://cloudflareinsights.com;`가 들어 있어야 한다(ZapBlur 페이지 참고). 없으면 브라우저가 스크립트를 막는다.
- 쿠키를 쓰지 않는 집계형 분석이다. 개인정보처리방침에 "웹페이지는 분석 없음" 같은 문구를 새로 쓰지 않는다.

확인 명령(0이 나와야 한다):

```bash
find . -name "*.html" -not -path "./.git/*" -not -path "./.claude/*" -not -path "./.gstack/*" ! -name "google*.html" ! -name "naver*.html" | xargs grep -L "f5af55d04e8f4922adb9e2283f789940" | wc -l
```

## 새 페이지를 만들면 함께 등록할 곳

- `sitemap.xml`: URL 추가. 번역본이 있으면 언어별 `<loc>`마다 `xhtml:link` alternates(en/ja/de/x-default 등)를 같이 넣는다.
- `llms.txt`: 해당 제품 섹션이나 Guides 섹션에 링크와 한 줄 설명.
- IndexNow: 따로 손대지 않는다. 배포 때 워크플로가 `sitemap.xml`의 모든 URL을 자동으로 보낸다.
- 푸시 전에 `python3 scripts/check_seo.py`로 sitemap과 페이지 메타데이터를 검증한다(배포 워크플로도 같은 검사를 돌린다).
- 블로그 글이면 `blog/index.html`(목록, JSON-LD `blogPost`·`ItemList`)과 제품 허브 `blog/<제품>/index.html`에도 추가한다.

## 다국어 페이지 규칙

- 경로는 `/<lang>/<경로>/`. 영어가 기본(접두어 없음)이고 `x-default`도 영어다.
- 각 언어 페이지는 자기 자신을 canonical로 두고, 모든 언어 버전에 같은 hreflang 묶음을 넣는다.
- 번역본은 한 단계 더 깊으므로 상대 경로에 `../`를 하나 더 붙인다.
- 블로그 글의 브레드크럼 제품 단계는 제품 페이지가 아니라 허브(`/blog/<제품>/`)를 가리킨다. 푸터의 제품 링크는 제품 페이지 그대로 둔다.
