# 시작하기

## 필수 요구사항

- Node.js 18.x 이상
- pnpm 8.x 이상
- Git

## 프로젝트 설정

1. 저장소 클론:
   ```bash
   git clone https://github.com/thekanon/DooboRepo.git
   cd DooboRepo
   ```

2. 의존성 설치:
   ```bash
   pnpm install
   ```

3. 개발 서버 실행:
   ```bash
   pnpm run dev
   ```
   - `http://localhost:3000` - 퀴즈 관리 백오피스
   - `http://localhost:6006` - Storybook (UI 컴포넌트 문서)

## 개발 환경 설정

### 권장 IDE: VS Code

권장 확장 프로그램:
- ESLint
- Prettier
- Tailwind CSS IntelliSense
- GitLens

### 환경 변수 설정

`.env.local` 파일을 생성하고 다음 변수를 설정하세요:

```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## 개발 워크플로우

1. 새 기능 개발 시 feature 브랜치 생성:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. 변경사항 커밋:
   ```bash
   git add .
   git commit -m "feat: 기능 설명"
   ```

3. 원격 저장소에 푸시:
   ```bash
   git push origin feature/your-feature-name
   ```

4. GitHub에서 develop 브랜치로 PR 생성

## 문제 해결

일반적인 문제 및 해결 방법:

### 빌드 오류
```
Error: Cannot find module '@doo/typescript-config'
```
해결 방법: `pnpm install`을 다시 실행하여 모든 내부 패키지가 올바르게 링크되도록 합니다.

### TypeScript 오류
```
Cannot find namespace 'JSX'
```
해결 방법: `compilerOptions`의 `baseUrl`을 확인하고 설정합니다.