# CHUNGWOO TOTAL - Company Website

(주)청우토탈 회사 소개 웹사이트

## Overview

플랜트 토목·구조 설계 전문 엔지니어링 기업 청우토탈의 정적 웹사이트입니다.

## Features

- 원페이지 반응형 디자인
- 다국어 지원 (한국어 / English / 日本語 / 中文)
- 스크롤 애니메이션 (숫자 카운트업, fade-in)
- 모바일 최적화
- 서버 불필요 (정적 호스팅)

## Tech Stack

- HTML5 / CSS3 / Vanilla JS
- Google Fonts (Inter, Noto Sans KR)
- No framework, no build step

## Deploy

정적 파일이므로 아래 서비스에 그대로 배포 가능:

- **Netlify**: 폴더 드래그앤드롭
- **GitHub Pages**: Settings > Pages > main branch
- **Cloudflare Pages**: Git 연동 자동 배포

## Structure

```
├── index.html          # 메인 페이지
├── style.css           # 스타일시트
├── script.js           # i18n + 애니메이션
├── lang/
│   ├── ko.json         # 한국어
│   ├── en.json         # English
│   ├── ja.json         # 日本語
│   └── zh.json         # 中文
├── assets/             # 이미지 (추후 추가)
└── README.md
```

## Development

```bash
# 로컬 미리보기
python3 -m http.server 8888
# http://localhost:8888 접속
```

## License

© 2024 CHUNGWOO TOTAL Co., Ltd. All Rights Reserved.
