# Git Branch 전략 및 컨벤션 가이드

## 1. 브랜치 구조
브랜치는 다음과 같이 구성합니다.

### main
- 최종 제출/배포용 브랜치
- 항상 안정화된 코드만 존재
- 개발 브랜치(dev)가 준비되면 main에 merge

### dev
- 개발이 모이는 브랜치
- 각 작업 브랜치에서 작업 완료 후 merge 대상
- 팀이 공동으로 사용하는 기본 개발 브랜치

### <커밋 컨벤션>/<작업 내용>
- 개별 기능 개발 브랜치
- `dev`에서 분기하여 작업 후, 다시 `dev`에 merge
- 네이밍 규칙: `<커밋 컨벤션>/<작업 내용>` 또는 `<커밋 컨벤션>/<작업 내용>`
    - 예: `feat/member-api`, `refactor/member-service`, `fix/login-bug`, `docs/api-spec`, `chore/dependency-update` 등

---

## 2. 브랜치 워크플로우

### 기능 개발

**1. 최신 dev 브랜치 동기화**
```text
git checkout dev
git pull origin dev
```

**2. 작업 브랜치 생성**
```text
git checkout -b feat/member dev
```

**3. 작업 및 커밋 반복**
```text
git add .
git commit -m "feat: add member entity"
```

**4. 원격 저장소 push**
```text
git push origin feat/member
```

**5. GitHub에서 PR 생성 (feat/member → dev)**
- 코드 리뷰 → 승인 후 merge

<img width="558" height="202" alt="Image" src="https://github.com/user-attachments/assets/008e0af9-fb49-46d4-94f0-44e929311d23" />

### 제출/배포

**1. dev 최신화**
```text
git checkout dev
git pull origin dev
```

**2. main으로 merge**
```text
git checkout main
git merge dev
git push origin main
```

---

## 3. 커밋 컨벤션

커밋 메시지는 **[타입]: [설명]** 형태를 따릅니다.

- **feat:** 새로운 기능 추가 및 개발
- **refactor:** 코드 리팩토링
- **fix:** 버그 수정 작업
- **style:** 코드 포맷팅, 세미콜론 누락, 디자인 작업 등의 비즈니스 로직이 변경되지 않는 단위
- **docs:** 문서 생성 및 수정
- **test:** 테스트 코드 추가/수정
- **chore:** 빌드 업무, 패키지 매니저 설정 등

### 예
```
feat: member signup API
feat: 사용자 회원가입 API를 구현한다.
fix: resolve NPE login service
docs: update README.md
```

또는 intellij 커밋 UI를 사용하는 경우

```
feat: 사용자 회원가입을 구현한다.
---
feat: 회원가입 dto 구현
feat: MemberRepository 구현
feat: 회원가입 서비스 구현
feat: 회원가입 api 구현
```

---

## 4. Pull Request 규칙

### 4-1) PR 기본
- PR은 반드시 **dev**을 대상으로 한다.
- 팀원 최소 n명 이상 리뷰 승인 후 merge.
- 가능하다면 작은 단위로 PR을 생성하여 리뷰 부담을 줄인다.

### 4-2) 코드 리뷰 방법
코드 리뷰는 해당 PR로 들어가서 변경된 코드를 보고 코멘트/승인/수정 요청 하시면됩니다. 
<img width="900" height="350" alt="Image" src="https://github.com/user-attachments/assets/06a11748-d27d-403c-b9f1-3a480e53c167" />

### 4-3) 코드 리뷰 후 PR을 변경하는 방법

다른 작업 없이 해당 branch로 이동해서 수정 후 commit 하면 자동적으로 PR이 변경됩니다.
```text
git add .
git commit -m "<커밋 메시지>"
git push origin <해당 브랜치 명>
```