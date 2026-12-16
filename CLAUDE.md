# 저장소 규칙

- 모든 HTML 페이지(index 포함, 새로 만드는 페이지 포함)의 `<head>` 안, `<meta charset>` 바로 다음 줄에 아래 태그를 반드시 넣는다. 검색엔진에 노출되지 않게 하기 위함.

```html
<meta name="robots" content="noindex, nofollow">
```

- robots.txt로 크롤링을 막지 않는다 (막으면 구글이 noindex를 읽지 못함).
