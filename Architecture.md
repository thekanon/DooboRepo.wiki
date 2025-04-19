# 아키텍처

## 모노레포 구조

DooboRepo는 Turborepo를 기반으로 한 모노레포 구조를 채택하고 있습니다. 이를 통해 코드 재사용성을 높이고 개발 효율성을 증대시키고 있습니다.

## 프로젝트 구조:
DooboRepo/
*  apps/
    * docs/            # 컴포넌트 문서화 (Storybook)
    * quiz-admin/      # 퀴즈 관리 백오피스
*  packages/
    *  common-ui/       # 공통 UI 컴포넌트
    *  eslint-config/   # ESLint 공통 설정
    * typescript-config/ # TypeScript 공통 설정

## 기술 스택

### 프론트엔드
- **React**: UI 컴포넌트 구축
- **Next.js**: 서버 사이드 렌더링 및 라우팅
- **TypeScript**: 타입 안정성
- **Storybook**: UI 컴포넌트 문서화

### 빌드 및 배포
- **Turborepo**: 모노레포 빌드 시스템
- **pnpm**: 패키지 관리
- **GitHub Actions**: CI/CD 자동화

## 배포 전략

프로젝트는 다음과 같은 브랜치 전략을 활용합니다:

1. **feature/\***: 기능 개발
2. **develop**: 개발 환경 (기능 통합)
3. **release/\***: 릴리스 준비
4. **main**: 프로덕션 환경

GitHub Actions 워크플로우는 자동으로:
- feature 브랜치에서 develop으로 PR 생성
- main 브랜치에서 릴리스 브랜치 생성
- GitHub 릴리스 및 태그 자동화

## 데이터 흐름

백오피스 시스템의 데이터 흐름은 다음과 같습니다:

1. 퀴즈 데이터 CRUD 작업
2. 통계 및 분석 데이터 처리
3. 사용자 인증(추후 구현)
4. 권한 기반 접근 제어(추후 구현)
