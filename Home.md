# Trouble Shooting
진행하면서 해결한 트러블 슈팅들 기록해두기.
## FE

***
## BE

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

### Type error: Layout "app/client/workspaceId/layout.tsx" does not match the required types of a Next.js Layout.
20.86   "OpenProfile" is not a valid Layout export field.
-> 