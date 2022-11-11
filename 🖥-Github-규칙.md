## Git Flow
- `main` 개발이 완료된 기능을 유지 및 병합
- `develop` main 브랜치에 새로운 기능을 추가하기 위한 브랜치
- `feature` develop을 기능별로 나누어 개발하기 위한 브랜치
    - feature 브랜치 이름은 issue labeling된 이슈 번호를 따 작성
- `hotfix` feature 브랜치 merge 이후 bug가 발견될 때 오류 수정을 위한 브랜치
    - hotfix 브랜치 이름은 feature 브랜치 이름을 사용

## Branch Naming
**형식 : `"유형/#이슈번호"`**

## Commit Convention
**형식 : `"유형: 내용"`**
- `feat` 기능 추가, 삭제, 변경 (코드 수정 발생)
- `design` UI 작업 및 이미지 추가
- `fix` 버그를 고친 경우 (코드 수정 발생)
- `build` 빌드 관련 파일 수정 (코드 수정 없음)
- `refactor` 코드 리팩토링 (코드 수정 발생)
- `style` 코드 형식, 정렬, 주석 등의 변경 (코드 수정 발생, 그러나 동작에 영향을 주지 않음)
- `test` 테스트 코드 추가, 삭제 변경 (코드 수정 없음. 테스트 코드에 관련된 모든 변경)
- `deploy` CI / CD 관련 설정 수정
- `docs` 문서 추가, 삭제 변경 (코드 수정 없음)
- `rename` 패키지 이동, 클래스 & 오브젝트 이름 변경
- `chore` 패키지 배포 설정 변경, 자잘한 수정 등 (코드 수정 없음)

커밋 내용은 한글로 작성

설명이 필요한 경우 상세 설명에 작성


## Issue Making 규칙
**제목 : `"기능 이름"`**

**담당자, 진행상황, 종류 총 3가지 Label 설정**

- 기능 추가 / 버그 신고 이슈
  - Issue 템플릿에 맞춰서 내용을 모두 작성
  - 기능 추가 시 Assignees에 본인 추가
- 그 외의 이슈
  - custom issue 생성하여 의미에 맞게 내용 구성하여 작성



## Github Label
| 진행 상황 | 설명 |
| --- | --- |
| To Do | 처리해야 하는 이슈 |
| In Progress | 현재 처리 중인 이슈 |
| Pending | 보류 중인 이슈 |
| Reviewing | 리뷰 중인 이슈 |
| Done | 처리된 이슈 |

| 종류 | 설명 |
| --- | --- |
| Feature | 기능 개발 |
| Design | 디자인 & 리소스 변경 |
| Question | 논의 / 질문 | Deploy |
| Fix | 버그 수정 |
| Setting | 안드로이드 외 환경 설정 |
| Docs | 문서 수정 |
| Refactor | 리팩토링 |
| Test | 테스트 코드 수정 |
| Deploy | CI / CD 관련 수정 |
| Style | 형식, 주석 수정 |
| Chore | 그 외의 것들 |


## Pull Request
**제목 : `"유형: #이슈번호 제목"`**

**담당자, 진행상황, 종류 총 3가지 Label 설정**

- **PR 당사자**
  - PR 보내기 전, sandbox 브랜치를 사용하여 기능 테스트 및 conflict 확인
  - PR 템플릿에 맞춰서 작성
  - 팀원 3명을 Reviewer에 등록
  - PR 등록 후 슬랙에 팀원들 @맨션 (시간대 상관 없음)
  - Development에 해당 PR의 이슈 연결
  - Approve 3개 받은 경우 merge

- **PR 보낸 사람 외**
  - 최소 2개 이상 코멘트 남기기
  - 이상 없을 시 Approve Label 추가


