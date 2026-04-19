# 정적 단일 페이지 블로그 구현 계획

> **에이전트 작업자용:** 필수 서브 스킬: superpowers:subagent-driven-development (권장) 또는 superpowers:executing-plans을 사용하여 이 계획을 작업 단위로 실행하세요. 체크박스(`- [ ]`) 문법으로 진행 상황을 추적합니다.

**목표:** 타이포그래피 중심의 단일 페이지 정적 블로그를 순수 HTML/CSS로 구축

**아키텍처:** index.html 하나에 모든 콘텐츠를 담는 단일 페이지. CSS는 별도 파일로 분리. GitHub Actions로 GitHub Pages에 자동 배포.

**기술 스택:** HTML, CSS (순수), GitHub Pages, GitHub Actions

---

### Task 1: 프로젝트 초기화

**Files:**
- Create: `package.json` (빌드 스크립트용)
- Modify: 기존 `index.html` (교체)

- [ ] **Step 1: 기존 index.html 백업 후 제거**

```bash
rm index.html
```

- [ ] **Step 2: package.json 생성**

```json
{
  "name": "day3-blog",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "echo 'No build step needed'"
  }
}
```

- [ ] **Step 3: 커밋**

```bash
git add package.json
git commit -m "chore: initialize project with package.json"
```

---

### Task 2: 글로벌 CSS 작성 (타이포그래피)

**Files:**
- Create: `src/styles/global.css`

- [ ] **Step 1: global.css 작성**

```css
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css');

*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 18px;
  line-height: 1.8;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  color: #1a1a1a;
  background-color: #fafafa;
  max-width: 680px;
  margin: 0 auto;
  padding: 0 24px;
}

a {
  color: #005580;
  text-decoration: none;
  border-bottom: 1px solid currentColor;
}

a:hover {
  color: #0088bb;
}

h1, h2, h3, h4 {
  font-weight: 700;
  line-height: 1.3;
  letter-spacing: -0.02em;
  margin-top: 2rem;
  margin-bottom: 1rem;
}

h1 {
  font-size: 2.4rem;
  margin-top: 0;
}

h2 {
  font-size: 1.6rem;
  padding-bottom: 0.3rem;
  border-bottom: 1px solid #e0e0e0;
}

h3 {
  font-size: 1.25rem;
}

p {
  margin-bottom: 1.2rem;
}

ul, ol {
  margin-bottom: 1.2rem;
  padding-left: 1.5rem;
}

li {
  margin-bottom: 0.4rem;
}

blockquote {
  border-left: 3px solid #005580;
  padding-left: 1rem;
  margin: 1.5rem 0;
  color: #555;
  font-style: italic;
}

code {
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
  font-size: 0.9em;
  background: #eee;
  padding: 0.15em 0.4em;
  border-radius: 3px;
}

pre {
  background: #1a1a1a;
  color: #e0e0e0;
  padding: 1.2rem;
  border-radius: 6px;
  overflow-x: auto;
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
  line-height: 1.6;
}

pre code {
  background: none;
  padding: 0;
}

hr {
  border: none;
  border-top: 1px solid #e0e0e0;
  margin: 3rem 0;
}

header {
  padding: 4rem 0 2rem;
}

header h1 {
  font-size: 1rem;
  font-weight: 400;
  letter-spacing: 0;
  text-transform: uppercase;
}

header h1 a {
  border-bottom: none;
  color: #1a1a1a;
}

nav {
  margin-bottom: 3rem;
}

nav a {
  margin-right: 1.5rem;
  font-size: 0.9rem;
  color: #888;
  border-bottom: none;
}

nav a:hover {
  color: #1a1a1a;
}

.post-list {
  list-style: none;
  padding: 0;
}

.post-list li {
  margin-bottom: 0.8rem;
  font-size: 1.1rem;
}

.post-list time {
  color: #aaa;
  font-size: 0.85rem;
  margin-right: 1rem;
}

footer {
  margin-top: 4rem;
  padding: 2rem 0;
  border-top: 1px solid #e0e0e0;
  font-size: 0.85rem;
  color: #aaa;
}

@media (max-width: 640px) {
  html {
    font-size: 16px;
  }
  body {
    padding: 0 16px;
  }
}
```

- [ ] **Step 2: 커밋**

```bash
git add src/styles/global.css
git commit -m "feat: add typography-focused global CSS"
```

---

### Task 3: index.html 작성

**Files:**
- Create: `index.html`

- [ ] **Step 1: index.html 작성**

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Day3 Blog</title>
  <meta name="description" content="타이포그래피 중심의 개인 블로그">
  <link rel="stylesheet" href="src/styles/global.css">
</head>
<body>
  <header>
    <h1><a href="/">Day3</a></h1>
    <nav>
      <a href="#posts">글</a>
      <a href="#about">소개</a>
    </nav>
  </header>

  <main>
    <section id="posts">
      <h2>최근 글</h2>
      <ul class="post-list">
        <li>
          <time datetime="2026-04-19">2026-04-19</time>
          <a href="#hello-world">첫 번째 글: 시작</a>
        </li>
      </ul>
    </section>

    <hr>

    <article id="hello-world">
      <h2>첫 번째 글: 시작</h2>
      <time datetime="2026-04-19">2026년 4월 19일</time>
      <p>
        타이포그래피 중심의 단일 페이지 블로그에 오신 것을 환영합니다.
        이 공간은 글과 생각을 기록하는 곳입니다.
      </p>
      <p>
        좋은 타이포그래피는 읽는 행위를 잊게 만듭니다.
        글자와 여백의 조화가 콘텐츠에 집중할 수 있는 환경을 만들어줍니다.
      </p>
      <blockquote>
        타이포그래피는 생각의 건축이다. — 로버트 브링허스트
      </blockquote>
      <p>
        이 블로그는 순수 HTML과 CSS로 만들어졌습니다.
        프레임워크 없이, 필요한 것만 담았습니다.
      </p>
    </article>

    <hr>

    <section id="about">
      <h2>소개</h2>
      <p>
        이 블로그는 다양한 주제를 자유롭게 다루는 개인 공간입니다.
      </p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Day3 Blog. All rights reserved.</p>
  </footer>
</body>
</html>
```

- [ ] **Step 2: 브라우저에서 확인**

```bash
# 파일을 브라우저에서 열어 렌더링 확인
start index.html
```

예상 결과: 타이포그래피 중심의 깔끔한 단일 페이지 블로그가 렌더링됨

- [ ] **Step 3: 커밋**

```bash
git add index.html
git commit -m "feat: add single-page blog with typography-focused design"
```

---

### Task 4: GitHub Actions 배포 워크플로우

**Files:**
- Create: `.github/workflows/deploy.yml`

- [ ] **Step 1: deploy.yml 작성**

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v4

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: '.'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

- [ ] **Step 2: 커밋**

```bash
git add .github/workflows/deploy.yml
git commit -m "feat: add GitHub Pages deploy workflow"
```

---

### Task 5: 최종 푸시 및 배포 확인

- [ ] **Step 1: 원격지에 푸시**

```bash
git push origin main
```

- [ ] **Step 2: GitHub Actions 실행 확인**

```bash
gh run list --limit 1
```

예상 결과: deploy 워크플로우가 트리거됨

- [ ] **Step 3: GitHub Pages 설정 확인**

저장소 Settings > Pages에서 Source가 "GitHub Actions"로 설정되어 있는지 확인
