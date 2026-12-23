# numberrush.kr — 넘버 러시 공식 웹사이트

《넘버 러시》(Number Rush) 공식 정적 웹사이트입니다. GitHub Pages로 **https://numberrush.kr** 에 게시됩니다.

- 제작·판권: 김형용
- 운영: 안심생존 (대표 김형용, 사업자등록번호 543-10-03240)
- 문의: neo9500@naver.com

## 구성

```
.
├── index.html          # 게임 소개, 하는 법, 특징, 단계 표, 게임 정보, 문의, 사업자 정보
├── privacy.html        # 개인정보처리방침 (시행일 2026-12-23)
├── 404.html            # GitHub Pages 404 페이지
├── CNAME               # numberrush.kr
├── favicon.svg
├── robots.txt
├── sitemap.xml
└── assets/
    ├── style.css       # 공용 스타일 (게임의 네온 팔레트: #5ff5d0 / #ff5fa2 / #ffd166 / #6ab7ff)
    └── icon.svg        # 앱 아이콘 (android/app/src/main/res/drawable/game_icon.xml 과 같은 도안)
```

정적 파일만 있습니다. JavaScript·외부 폰트·분석 도구·쿠키를 쓰지 않습니다.

## 수정 방법

- 파일을 고친 뒤 `main` 브랜치에 커밋·푸시하면 GitHub Pages가 자동으로 다시 게시합니다(보통 1~2분).
- 게임의 기능이나 개인정보 처리 내용이 바뀌면 `index.html`(특징·게임 정보)과 `privacy.html`을 함께 최신 사실에 맞게 고쳐 주세요.
- 이 사이트에는 게임 코드·랭킹 서버 코드·키·광고 ID 등 비공개 자산을 넣지 않습니다.

## 도메인 · DNS

- 도메인 등록기관: (주)닷네임코리아 (만료 2027-12-23)
- 네임서버: `jasmine.ns.cloudflare.com` / `miles.ns.cloudflare.com` (닷네임 기본값 유지)
- DNS 레코드 (닷네임코리아 DNS 레코드 설정)
  - `A` `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `CNAME` `www` → `neo9500.github.io`
- GitHub Pages 설정: `main` 브랜치 루트, Custom domain `numberrush.kr`, Enforce HTTPS
