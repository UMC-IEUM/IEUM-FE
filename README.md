# 🌱 이음 (IEUM) - Frontend

> 흩어진 경험을 연결하여 나만의 이야기를 완성하다.

## 📌 프로젝트 소개

이음(IEUM)은 일상 속 다양한 활동과 경험을 기록하고, AI 기반 맞춤형 질문을 통해 경험을 구체화하여 취업 준비에 활용할 수 있도록 돕는 서비스입니다.

단순한 경험 기록을 넘어 자신의 경험을 체계적으로 정리하고, 자기소개서 및 면접에 활용할 수 있도록 지원합니다.

## ✨ 주요 기능

- 회원가입 및 로그인
- 활동 및 경험 기록 관리
- AI 기반 맞춤형 질문
- 경험 카드 생성 및 관리
- 캘린더 및 일정 관리
- 경험 검색 및 취업 준비 지원

## 🛠️ Tech Stack

| Category        | Technology            |
| --------------- | --------------------- |
| Framework       | React                 |
| Language        | TypeScript            |
| Build Tool      | Vite                  |
| Styling         | Tailwind CSS          |
| Server State    | TanStack Query        |
| Client State    | Zustand               |
| Routing         | React Router          |
| HTTP Client     | Axios                 |
| Package Manager | pnpm                  |
| Collaboration   | GitHub, Figma, Notion |

※ 기술 스택은 개발 진행 및 팀 내 협의에 따라 변경될 수 있습니다.

## 🌿 Branch Strategy

| Branch     | Description                       |
| ---------- | --------------------------------- |
| main       | 최종 배포 및 안정적인 서비스 운영 |
| develop    | 개발 기능 통합 및 테스트          |
| feat/*     | 새로운 기능 개발                  |
| fix/*      | 버그 수정                         |
| refactor/* | 코드 리팩토링                     |
| chore/*    | 개발 환경 및 설정 변경            |
| docs/*     | 문서 작성 및 수정                 |
| style/*    | 코드 스타일 및 UI 스타일 수정     |
| hotfix/*   | 긴급 오류 수정                    |

### 브랜치 네이밍 규칙

`{type}/{scope}-{short-description}`

- type은 소문자로 작성합니다.
- scope는 작업 대상이나 기능을 간결하게 작성합니다.
- description은 kebab-case로 작성합니다.

**Example**

- `feat/auth-login`
- `feat/record-create`
- `feat/experience-card`
- `fix/calendar-date`
- `refactor/common-button`
- `chore/project-init`

### 브랜치 운영 방식

- main과 develop 브랜치에는 직접 Push하지 않습니다.
- develop 브랜치를 기준으로 기능 브랜치를 생성합니다.
- 작업 완료 후 Pull Request를 통해 develop에 Merge합니다.
- 개발 및 테스트가 완료되면 develop에서 main으로 Merge합니다.
- 긴급 오류 수정은 hotfix 브랜치를 활용합니다.

## 📝 Commit Convention

### 커밋 메시지 형식

`[Type] 작업 내용`

- Type의 첫 글자는 대문자로 작성합니다.
- 작업 내용은 한글로 간결하게 작성합니다.
- 메시지 마지막에 마침표를 붙이지 않습니다.
- 하나의 커밋에는 가능한 한 하나의 작업 단위를 포함합니다.

| Type     | Description                   |
| -------- | ----------------------------- |
| Feat     | 새로운 기능 추가              |
| Fix      | 버그 수정                     |
| Chore    | 환경 설정 및 패키지 관리      |
| Refactor | 코드 리팩토링                 |
| Docs     | 문서 작성 및 수정             |
| Style    | 코드 스타일 및 UI 스타일 수정 |
| Hotfix   | 긴급 오류 수정                |

**Example**

- `[Feat] 로그인 페이지 구현`
- `[Feat] 경험 기록 등록 기능 구현`
- `[Fix] 캘린더 날짜 선택 오류 수정`
- `[Refactor] 공통 버튼 컴포넌트 분리`
- `[Chore] 프로젝트 초기 환경 설정`
- `[Docs] README 작성`

## 🔍 Pull Request & Code Review

- 작업 시작 전 Issue를 생성하여 작업 내용을 공유합니다.
- 작업 완료 후 Pull Request를 생성합니다.
- PR에는 작업 내용, 주요 변경 사항 및 관련 Issue를 작성합니다.
- UI 변경 사항이 있는 경우 스크린샷을 첨부합니다.
- 팀원의 PR을 확인하고 가능한 한 적극적으로 코드 리뷰 및 Approve를 진행합니다.
- 리뷰 승인을 필수로 강제하지 않으며, 작업 상황에 따라 PR 작성자가 Merge할 수 있습니다.
- 공통 컴포넌트 및 프로젝트 구조 등 다른 팀원의 작업에 영향을 줄 수 있는 변경 사항은 사전에 공유합니다.
- Merge 이후 작업이 완료된 브랜치는 삭제합니다.

## 💻 Development Guide

- 작업 시작 전 develop 브랜치의 최신 변경 사항을 반영합니다.
- 패키지 변경 사항이 있는 경우 `pnpm install`을 실행합니다.
- 기능별 브랜치를 생성하여 작업을 진행합니다.
- 공통 컴포넌트의 재사용성과 코드의 일관성을 고려합니다.
- 환경변수 및 민감한 정보는 GitHub에 업로드하지 않습니다.
- PR 생성 전 빌드 및 주요 기능의 정상 동작 여부를 확인합니다.

## 🤝 Collaboration

서로의 코드를 존중하고 적극적으로 소통하며, 함께 성장하는 개발 문화를 지향합니다.

컨벤션은 팀원 간 협의를 통해 지속적으로 개선합니다.
