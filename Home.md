# Trouble Shooting
진행하면서 해결한 트러블 슈팅들 기록해두기.
## FE

***
## BE
**폴더별 역할
<html>
<body>
<html>
<body>
<!--StartFragment--><html><head></head><body>
폴더 경로 | 역할 (DDD 기준) | 설명
-- | -- | --
domain/ | 도메인 계층 (Domain Layer) | 비즈니스 규칙을 담는 핵심 계층. 엔티티, 밸류 오브젝트, 도메인 서비스 등이 위치. 실제 비즈니스 의도가 구현되는 곳
schema/ | 인터페이스 계층의 DTO | 외부와 데이터 교환을 위한 순수 구조체. UI나 API 요청/응답을 위한 자료구조 (입출력 전용)
router/ | 인터페이스 계층 (Interface Layer) | 클라이언트와 직접 통신하는 Web API. 요청을 받아 application/service 계층으로 위임
service/ | 애플리케이션 계층 (Application Layer) | 유스케이스/시나리오를 정의하고 도메인 객체들을 조합. 트랜잭션 단위도 여기서 담당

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