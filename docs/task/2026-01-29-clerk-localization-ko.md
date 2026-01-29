# 작업: Clerk 컴포넌트 한국어 로컬라이제이션

## 요청

- [Clerk 로컬라이제이션 가이드](https://clerk.com/docs/guides/customizing-clerk/localization)와 웹 검색·공식 문서를 바탕으로 Clerk 컴포넌트를 한국어로 표시하도록 적용.

## 참고 문서

- [Localization (Clerk)](https://clerk.com/docs/guides/customizing-clerk/localization)
- `@clerk/localizations`: 한국어 키 `koKR` (BCP 47: ko-KR) 지원

## 수행 내용

### 현재 적용 상태 (이미 적용됨)

1. **패키지**
   - `package.json`에 `@clerk/localizations` 포함 (`^3.26.3`).

2. **Root Layout (`app/layout.tsx`)**
   - `import { koKR } from "@clerk/localizations"` 로 한국어 로컬 리소스 사용.
   - `<ClerkProvider localization={koKR}>` 로 앱 전체 Clerk 컴포넌트에 한국어 적용.
   - `<html lang="ko">` 로 문서 언어를 한국어로 설정.

3. **적용 범위**
   - Sign In / Sign Up 폼, 버튼, 에러 메시지 등 앱에서 사용하는 **Clerk 컴포넌트**의 문구가 한국어(koKR)로 표시됨.
   - **Clerk 호스팅 Account Portal**은 가이드에 따라 계속 영어로 유지됨.

### 추가 작업

- `app/layout.tsx` 상단에 Clerk 한국어 로컬라이제이션 사용 근거 및 문서 링크를 설명하는 JSDoc 주석 추가.

## 커스텀 문구가 필요한 경우

특정 버튼/메시지만 바꾸려면 `localization`에 객체를 넘겨 덮어쓸 수 있음.

```tsx
// 예: "계속" 버튼 문구만 변경
const localization = {
  ...koKR,
  formButtonPrimary: '시작하기',
};

<ClerkProvider localization={localization}>
```

에러 메시지 등은 `unstable__errors` 키로 커스터마이즈 가능 (공식 en-US 로컬 파일 참고).

## 요약

- Clerk UI는 **이미 `koKR`로 한국어 적용**된 상태이며, 가이드 권장 방식과 동일하게 구성되어 있음.
- 추가로 바꾸고 싶은 문구가 있으면 `localization` 객체로 `koKR`를 스프레드한 뒤 해당 키만 오버라이드하면 됨.
