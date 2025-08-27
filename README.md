# TypeScript + Node.js + Tailwind CSS 프로젝트

현대적인 웹 개발을 위한 TypeScript, Node.js, Tailwind CSS 기술 스택 프로젝트입니다.

## 🚀 기술 스택

- **TypeScript** - 정적 타입 검사가 가능한 JavaScript 상위 집합
- **Node.js** - JavaScript 런타임 환경
- **Express.js** - Node.js 웹 애플리케이션 프레임워크
- **Tailwind CSS** - 유틸리티 우선 CSS 프레임워크
- **PostCSS** - CSS 전처리기

## 📁 프로젝트 구조

```
├── src/
│   ├── index.ts          # 메인 서버 파일
│   └── input.css         # Tailwind CSS 입력 파일
├── public/
│   └── index.html        # 메인 HTML 파일
├── dist/                 # 빌드된 파일들 (자동 생성)
├── package.json          # 프로젝트 의존성 및 스크립트
├── tsconfig.json         # TypeScript 설정
├── tailwind.config.js    # Tailwind CSS 설정
├── postcss.config.js     # PostCSS 설정
└── README.md             # 프로젝트 설명서
```

## 🛠️ 설치 및 실행

### 1. 의존성 설치

```bash
npm install
```

### 2. 개발 모드 실행

```bash
# TypeScript 컴파일 및 Tailwind CSS 빌드
npm run tailwind:build

# 새 터미널에서 서버 실행
npm run dev
```

### 3. 프로덕션 빌드

```bash
# TypeScript 컴파일
npm run build

# Tailwind CSS 프로덕션 빌드
npm run tailwind:build-prod

# 서버 실행
npm start
```

## 📝 사용 가능한 스크립트

- `npm run build` - TypeScript 컴파일
- `npm run start` - 컴파일된 JavaScript 실행
- `npm run dev` - 개발 모드로 TypeScript 직접 실행
- `npm run watch` - TypeScript 파일 변경 감지 및 자동 컴파일
- `npm run tailwind:build` - Tailwind CSS 개발 모드 빌드 (파일 변경 감지)
- `npm run tailwind:build-prod` - Tailwind CSS 프로덕션 빌드 (최적화)

## 🌐 접속

개발 서버 실행 후 브라우저에서 다음 주소로 접속:

- **메인 페이지**: http://localhost:3000
- **API 엔드포인트**: http://localhost:3000/api/hello

## 🎨 Tailwind CSS 커스텀 스타일

프로젝트에는 다음과 같은 커스텀 스타일이 포함되어 있습니다:

### 기본 스타일
- Inter 폰트 적용
- 기본 색상 및 타이포그래피 설정

### 컴포넌트 클래스
- `.btn` - 기본 버튼 스타일
- `.btn-primary` - 주요 버튼 스타일
- `.btn-secondary` - 보조 버튼 스타일
- `.card` - 카드 컴포넌트 스타일
- `.input` - 입력 필드 스타일

### 유틸리티 클래스
- `.text-gradient` - 그라데이션 텍스트
- `.shadow-soft` - 부드러운 그림자 효과

## 🔧 개발 팁

1. **TypeScript**: `src/` 디렉토리에서 TypeScript 파일을 작성하세요.
2. **Tailwind CSS**: `src/input.css`에서 커스텀 스타일을 추가하세요.
3. **정적 파일**: `public/` 디렉토리에 정적 파일을 배치하세요.
4. **API 개발**: `src/index.ts`에서 Express.js 라우트를 추가하세요.

## 📚 추가 리소스

- [TypeScript 공식 문서](https://www.typescriptlang.org/)
- [Node.js 공식 문서](https://nodejs.org/)
- [Express.js 공식 문서](https://expressjs.com/)
- [Tailwind CSS 공식 문서](https://tailwindcss.com/)

## 🤝 기여하기

1. 이 저장소를 포크하세요
2. 기능 브랜치를 생성하세요 (`git checkout -b feature/amazing-feature`)
3. 변경사항을 커밋하세요 (`git commit -m 'Add some amazing feature'`)
4. 브랜치에 푸시하세요 (`git push origin feature/amazing-feature`)
5. Pull Request를 생성하세요

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.


