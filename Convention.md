## 🔸 Commit message

### Rule
- 하나의 커밋은 되도록 하나의 작업(Issue)으로 한다.

### Template

```[#Issue-No.] Tag: Summary```

- Issue Number : 해당 커밋 작업의 Issue 번호를 첨부

- Tag : 하단 참조

- Summary : 변경 내용을 간략하지만 확실히 알 수 있도록 한글로 작성

<br>

|Tag|Description|
|:-:|:-|
|feat|새로운 기능 추가<br>기존 기능을 요구 사항에 맞게 수정|
|fix|기능에 대한 버그 수정|
|refactor|기능의 변화가 아닌 코드 리팩터링<br>ex) 변수 이름 변경|
|design|기능에는 변화 없는 css변경|
|docs|문서(주석) 수정|
|test|테스트 관련 코드|
|build|빌드 관련 수정|
|style|코드 스타일, 포맷팅에 대한 수정|
|release|버전 릴리즈<br>통합 및 배포와 관련된 작업|
|!HOTFIX|급하게 치명적인 버그를 고쳐야하는 경우|

<br>

## 🔸 Template

### Issue

이슈 템플릿은 라벨과 프로젝트를 지정해야한다.

- Title

   ```
   [scope] title
   // scope: 해당 이슈와 관련된 도메인
   // title: 작업에 대한 요약
   // ex)[Member] 멤버 등록 기능 구현
   ```

- Body

   ```
   ### 작업 내용에 대한 설명
   ex) Todo 생성 기능

   ### 해당 기능을 구현하기 위해 할 일
   - [ ] Job1
   - [ ] Job2
   - [ ] Job3

   ### 예상 작업 시간
   ex) 3h, 1d
   ```

### Pull Request

```
## 개요

## 작업 사항

## 변경 사항 (존재할 경우)

## 기타
```

<br>

## 🔸 Git Rule

- PR할 경우 2명 이상의 승인이 되어야 Merge가 가능하다.

- 개인 브랜치에서 작성 후 dev 브랜치로 PR 요청
