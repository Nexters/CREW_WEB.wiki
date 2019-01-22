```
src
├── App.css (App Global Css)
├── App.test.tsx (App TestCase)
├── App.tsx (Router Wrapper)
├── Router.tsx (App의 Routing을 담당하는 Container)
├── components (React Component를 모아둔 Directory)
|  ├── ApplicantItem (지원자 아이템 Component, 주로 리스트에서 목록을 표시할 때 사용됨)
|  ├── Button (기본적인 버튼)
|  ├── Gnb (기본적인 GNB)
|  ├── LoginButton (LoginButton Component)
|  ├── SelectCard (포지션 선택에서 사용되는 Select Card Component)
|  ├── _DefaultComnponent (DefaultComponent 이것이 Skeleton Component로 이것을 복제해서 다른 Comnponent를 만드는데 사용)
|  └── index.ts
├── constants
|  └── colors.ts
├── index.css
├── index.tsx
├── logo.svg
├── mocks
|  └── Applicants.ts
├── models
|  ├── Applicant.ts
|  └── Form.ts
├── react-app-env.d.ts
├── reducers
|  └── rootReducer.ts
├── sagas
|  └── rootSaga.ts
├── serviceWorker.ts
└── views
   ├── ApplicantView
   ├── LandingView
   ├── LoginView
   ├── SelectPositionView
   ├── _DefaultView
   └── index.ts
```