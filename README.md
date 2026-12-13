# jiwon.log

만들고, 재 보고, 정리한 것들을 적는 개인 블로그입니다.

- 사이트: https://myproject-jiwon.github.io/
- 피드: https://myproject-jiwon.github.io/feed.xml
- 사이트맵: https://myproject-jiwon.github.io/sitemap.xml

## 구성

| 경로 | 역할 |
| --- | --- |
| `_config.yml` | Jekyll 설정 (제목, URL, 플러그인, permalink) |
| `_layouts/default.html` | 공통 뼈대 (헤더·푸터·head) |
| `_layouts/home.html` | 첫 화면 (소개 한 줄, 분류 줄, 글 목록) |
| `_layouts/post.html` | 글 본문 (제목·날짜·분류·읽기 시간·이전/다음 글) |
| `_layouts/page.html` | 일반 페이지 (소개 등) |
| `_layouts/categories.html` | 분류 모아 보기 |
| `assets/css/style.css` | 전체 스타일 (라이트/다크, 반응형) |
| `index.md` | 홈 |
| `categories.md` | 분류 페이지 (`/categories/`) |
| `about.md` | 소개 |
| `_posts/` | 글 (파일명 `YYYY-MM-DD-slug.md`) |

## 글 추가하기

1. `_posts/`에 `2026-12-20-slug.md` 형식으로 파일을 만듭니다.
2. front matter에 `layout: post`, `title`, `date`, `categories`, `tags`, `description`을 넣습니다.
3. 커밋하면 1~2분 뒤 사이트에 반영됩니다.

분류는 `site.categories`에서 자동으로 만들어집니다. 글의 `categories:`에 새 이름을 넣으면 홈의 분류 줄과 `/categories/` 페이지에 그대로 추가됩니다.

빌드는 GitHub Pages가 Jekyll로 자동 처리합니다.
