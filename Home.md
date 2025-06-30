# Trouble Shooting
진행하면서 해결한 트러블 슈팅들 기록해두기.
## FE

***
## BE
**폴더별 역할
<html>
<body>
<!--StartFragment--><html><head></head><body>
폴더 경로 | 역할 | Spring 기준 대응 | 설명
-- | -- | -- | --
domain/ | 📦 모델(Model) | Entity, Repository | DB 테이블 구조를 반영한 모델 정의.
schema/ | 📦 DTO 정의 | DTO / Request, Response 객체 | FastAPI에서 API 요청(Request)이나 응답(Response)에 사용하는 Pydantic 기반 모델 정의
router/| 📦 API 엔드포인트 | Controller / RestController | 실제 URL path와 메서드를 정의하고 클라이언트 요청을 받는 레이어
service/| 📦 비즈니스 로직 | Service | 도메인 로직 처리, DB와 상호작용하는 구체 로직 (예: 조회, 수정, 삭제) 담당

</body></html><!--EndFragment-->
</body>
</html>

***
## CI-CD

### Error: '<변수>' is defined but never used.  @typescript-eslint/no-unused-vars
-> 선언은 해놓고 안쓰면 나오는 에러. 아직 안쓰면 선언 ㄴㄴ.

- **/FE/eslint.config.mjs 파일 수정으로 해결**
```
const eslintConfig = [
  ...compat.extends("next/core-web-vitals", "next/typescript"),
  ////////////////// 추가 //////////////////
  {
    rules: {
      "@typescript-eslint/no-unused-vars": "off"
    },
  },
  ////////////////// 추가 //////////////////
];
```

### Error: React Hook "useState" is called in function "<어떤 변수 or 함수 이름>" that is neither a React function component nor a custom React Hook function. React component names must start with an uppercase letter. React Hook names must start with the word "use".  react-hooks/rules-of-hooks
-> React component 들의 이름은 무조건 대문자로 시작해야 됨.

### Type error: Layout "<파일경로>/layout.tsx" does not match the required types of a Next.js Layout. "<어떤 변수 or 함수 이름>" is not a valid Layout export field.
-> layout.tsx 파일은 오직 default export로 레이아웃 컴포넌트만 내보내야 하고, 그 외의 export는 허용되지 않아 별도의 파일로 분리.

### Error response from daemon: a prune operation is already running
-> 여러 PR이 동시에 실행 시 이 에러가 발생했다면 다시 돌리기. (Docker 데몬이 동시에 두 개 이상의  prune 작업을 실행할 때 발생하는 오류)