## Type
- **[Feature]** : 새로운 기능 구현
- **[Mod]** : 코드 수정 및 내부 파일 수정
- **[Add]** : 부수적인 코드 추가 및 라이브러리 추가, 새로운 파일 생성
- **[Chore]** : 버전 코드 수정, 패키지 구조 변경, 타입 및 변수명 변경 등의 작은 작업
- **[Delete]** : 쓸모없는 코드나 파일 삭제
- **[UI]** : UI 작업
- **[Fix]** : 버그 및 오류 해결
- **[Hotfix]** : issue나 QA에서 문의된 급한 버그 및 오류 해결
- **[Merge]** : 다른 브랜치와의 MERGE
- **[Move]** : 프로젝트 내 파일이나 코드의 이동
- **[Rename]** : 파일 이름 변경
- **[Refactor]** : 전면 수정
- **[Docs]** : README나 WIKI 등의 문서 개정


## Branch Convention

### 이슈 `[유형] where / what`

    - [Feature] home / ui 구현
    - [Feature] home / api 연결
    - [Fix] home / ui error 해결
    
### 브랜치 파기 `유형/#번호-what`

    - feature / fix 
    - ex) feature/#11-home-api-connect

### 커밋 하기 `유형 #이슈번호: 설명`

     - Feature #7: Create home ui component


4. PR 올리기  `[유형/#번호] what`

    - ex) Issue #11에 대해서 완료한 경우 : `[Feature/#11] 홈뷰 api 연결`
    
5. Approve 후 Merge
    - 본인 제외 모두의 팀원들에게 Approve 후 Merge