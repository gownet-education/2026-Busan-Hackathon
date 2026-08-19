# 2026 부산 해커톤 안내 웹사이트

일정 · 오시는 길 · 층별 안내가 담긴 1페이지 웹앱입니다. 폰트(Google Fonts)만 외부에서 불러오고, 나머지(CSS·JS·이미지)는 `index.html` 한 파일 안에 모두 들어있습니다.

## GitHub Pages로 올리는 법

1. GitHub에서 새 저장소를 만듭니다 (예: `busan-hackathon-2026`).
2. 이 폴더 안의 `index.html`, `.nojekyll` 파일을 저장소 루트에 올리고 커밋 · 푸시합니다.
   ```bash
   git init
   git add index.html .nojekyll
   git commit -m "add hackathon site"
   git branch -M main
   git remote add origin <저장소 주소>
   git push -u origin main
   ```
3. 저장소 **Settings → Pages**로 이동해서 Source를 `main` 브랜치 / `/ (root)`로 지정하고 저장합니다.
4. 잠시 후 `https://<계정명>.github.io/<저장소이름>/` 주소로 접속하면 사이트가 열립니다.

`.nojekyll`은 GitHub Pages가 파일을 Jekyll로 한 번 더 처리하지 않도록 막아주는 빈 파일이라, 그대로 같이 올리면 됩니다.
