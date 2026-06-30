# 임재범 아저씨 아카이브

Hugo로 만든 이미지 없는 정적 아카이브입니다. GitHub Actions가 `main` 브랜치에 push될 때 사이트를 빌드하고 GitHub Pages로 배포합니다.

## 로컬 실행

```bash
hugo server -D
```

## 배포

1. 이 폴더의 내용을 GitHub 저장소 루트에 둡니다.
2. GitHub 저장소의 Settings > Pages에서 Source를 GitHub Actions로 바꿉니다.
3. `main` 브랜치에 push하면 `.github/workflows/hugo.yaml`이 `public` 폴더를 빌드해 Pages에 배포합니다.

## 기록 추가

```bash
hugo new archive/new-record.md
```

생성된 파일의 front matter에서 `title`, `summary`, `typeLabel`, `status`를 정리한 뒤 본문을 작성합니다.

## 참고

- Hugo GitHub Pages 배포 문서: https://gohugo.io/host-and-deploy/host-on-github-pages/
- GitHub Pages custom workflow 문서: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
