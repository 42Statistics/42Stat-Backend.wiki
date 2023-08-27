1. github projects 사용법
    - projects_Backlog 에 해야하는 일 추가
    - 이번 iteration 에서 할 Backlog 의 카드를 issue 로 변경
      - projects_Ready 로 자동 이동 됨
      - Labels, Prioritym Size, iteration 등록
      - 상세한 작업 내용 기록
    - 작업 시작 시 projects_In progress 로 이동
      - Assignees 등록
2. branch 생성
    - branch 이름: <feat, fix, refactor, style>/name
3. 코드 작업
    - [코드 컨벤션](https://github.com/42Statistics/42Stat-Backend/wiki/5%E2%80%901-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98-%5B%EC%9D%B4%EB%8F%99%EC%A4%91%5D)
    - [커밋 컨벤션](https://github.com/42Statistics/42Stat-Backend/wiki/5%E2%80%902-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98)
4. [rebase & squash commit](https://github.com/42Statistics/42Stat-Backend/wiki/5%E2%80%903-rebase-&-squash-commit)
5. pull request & delete branch
    - pull request 전 체크 사항
        - git branch
        - eslint `pnpm lint:peek`
        - 구현한 기능 및 관련된 기능들에 대해 정상 작동 테스트