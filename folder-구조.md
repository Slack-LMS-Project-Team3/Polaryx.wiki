## FE 프로젝트 구조<br/>
app : Next.js route 및 layout 정의<br/>
apis : 공통 fetch wrapper(api가 중복 선언되는 것과 재사용성을 높이기 위해 api를 한곳에서 관리하기 위함).<br/>
auth : 인증 상태 관리<br/>
components : 재사용 가능한 UI 컴포넌트 모음<br/>
hooks : 커스텀 훅(hook은 TS로 작성한 기본 함수에서도 hook을 걸어서 react의 기능을 사용할 수 있도록 도와줍니다. state, effect등 react의 기능들을 hook을 걸어서 사용할 수 있게 합니다).<br/>
store : 전역 상태 저장소<br/>
utils : 날짜 및 시간 포맷 등에 사용될 유틸 함수<br/>

```
app/
├── page.tsx
├── layout.tsx
├── global.css
├── [workspaceId]/
│   ├── layout.tsx                  # 최상단바, 사이드바, 탭, 프로필 등
│   ├── @sidebar/
│   │   └── page.tsx
│   ├── @profile/
│   │   ├── page.tsx
│   │   └── [tabId]/
│   │       ├── layout.tsx          # tab 헤더, 메시지, 채팅 입력창 포함
│   │       ├── @tabHeader/
│   │       │   └── page.tsx
│   │       ├── @messageArea/
│   │       │   └── page.tsx
│   │       └── @chatArea/
│   │           └── page.tsx
│   └── admin/
│       ├── 회원 관리/
│       │   └── page.tsx
│       ├── 그룹 관리/
│       │   └── page.tsx
│       └── 역할 관리/
│           └── page.tsx
│
apis/                  # 공통 fetch wrapper
├── message.ts

auth/
├── login.ts # 로그인 기능
└── storage.ts # 토큰 관리

components/
├── chat-text-area/ # 채팅 입력창
│   ├── tiptap.tsx
│   ├── toolbar.tsx
│   └── styles.scss
├── tiptap-icons/
│   └── ...icons.tsx
└── ui/
    └── ...shadcn-ui

hooks/
├── useMobile.ts # 자주 쓰는 동작을 커스텀하여 만든 hook.

public/
└── ...images # 정적 file

store/
└── channelStore.ts # 전역 상태 관리

utils/
├── date.ts # 날짜 및 시간 format
```