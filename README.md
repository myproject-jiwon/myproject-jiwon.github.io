# RF·PCB 실측 노트

RF와 PCB를 처음 만지는 사람을 위한 실측 기록 블로그입니다.

- 블로그: https://myproject-jiwon.github.io/
- 피드: https://myproject-jiwon.github.io/feed.xml
- 사이트맵: https://myproject-jiwon.github.io/sitemap.xml

## 구성

| 경로 | 역할 |
| --- | --- |
| `_config.yml` | Jekyll 설정 (제목, URL, 플러그인, permalink) |
| `_layouts/default.html` | 공통 뼈대 (헤더·푸터·head) |
| `_layouts/home.html` | 첫 화면 (히어로 + 카드형 글 목록) |
| `_layouts/post.html` | 글 본문 (제목·날짜·읽기 시간·태그·이전/다음 글) |
| `_layouts/page.html` | 일반 페이지 (소개 등) |
| `assets/css/style.css` | 전체 스타일 (라이트/다크, 반응형) |
| `index.md` | 홈 |
| `about.md` | 소개 |
| `_posts/` | 글 (파일명 `YYYY-MM-DD-slug.md`) |

## 글 추가하기

1. `_posts/`에 `2026-12-20-slug.md` 형식으로 파일을 만듭니다.
2. front matter에 `layout: post`, `title`, `date`, `categories`, `tags`, `description`을 넣습니다.
3. 커밋하면 1~2분 뒤 사이트에 반영됩니다.

빌드는 GitHub Pages가 Jekyll로 자동 처리합니다.
