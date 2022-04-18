### 미팅 👫

- 우리 사이(~~처음보는 사이~~)에 호칭 ‘님’ 없이 닉네임으로
- 아침 스크럼은 스크럼만!
    - 시간 : 10:00 ~ 10:30
    - 내용 : 오늘 컨디션 공유 / 어제 무엇을 했나요? / 오늘 무엇을 할 건 가요? / 미니 데모 공유
- 회의
    - 정기 회의 : 아침 스크럼 끝나고
    - 긴급 회의 : 슬랙 DM @태그로 소환
- 저녁 스크럼 : FE, BE 팀 별도 회고

---

### 디렉토리

- 하나의 저장소에서 두 개의 팀이 개발하기에, 루트 디렉토리 기준 FE, BE 구분하여 사용
```text

└── .github
├── FE
└── BE 
```

---

### 브랜치 전략
```text
└── team03 : 배포 브랜치
     ├── dev-FE : FE 개발 통합 브랜치
     │    ├── FE-feature-내용1 : 기능 구현 브랜치 
     │    └── FE-feature-내용2
     └── dev-BE : BE 개발 통합 브랜치
           ├── BE-feature-내용1 : 기능 구현 브랜치
           └── BE-feature-내용2

feature 브랜치 네이밍
[BE|FE]-<feature>-<세부내용>
예시: BE-feature-card-add
```

---

### 커밋 컨밴션

| 커밋 타입  | 설명                                          |
| ---------- | --------------------------------------------- |
| `Feat`     | 새로운 기능 추가                              |
| `Fix`      | 버그 수정                                     |
| `Docs`     | 문서 작업 수정                                |
| `Refactor` | 코드 리팩토링                                 |
| `Style`    | 코드 컨벤션 수정 (함수/변수명 변경 포함)      |
| `Test`     | 테스트 코드 작성                              |
| `Chore`    | 소스 코드를 건들지 않는 작업 (빌드 업무 수정) |
| `Design`   | 디자인 (스토리 보드) 작업                     |
| `Build`    | 빌드 관련 작업                    |

예시
```
Fix: 00 메서드 NPE 발생 수정

- 00에서 00 참조시 문제 발생
- ~~~을 ~~~으로 수정

```

`merge commit`에만 끝에 `ref: #13 #4`와 같이 이슈번호 추가하기

---

### Github 저장소 관리

#### Projects
- FE, BE 별 1개 씩 Project 생성 및 관리

#### Issues
- Templates 활용한 통일된 Issues 작성([Files: .github](https://github.com/Louie-03/sidedish/tree/team-03/.github))
- 각 Issues에 소속 라벨과 내용 라벨 추가하여 사용 (e.g. BE팀의 Bug Issues라면 BE , Bug 라벨 추가)
- Issues 생성 시 Projects와 연결
- 소속 별 Milestones 생성 관리

#### PR
- Templates 활용한 통일된 PR 작성(.github 폴더)
- PR 생성 시 Issues와 연결


---

**작성자** : `쿠킴`
