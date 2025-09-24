# 실시간 팀 스케줄 (ZIP 배포용)

이 프로젝트는 **단일 정적 사이트**로, Vercel(또는 어떤 정적 호스팅)이든 ZIP 업로드만으로 배포할 수 있습니다.
Firebase Realtime Database를 사용해 **실시간 공유/동기화**가 됩니다.

## 빠른 시작 (3분)

1. `config.js` 파일을 열어 `firebaseConfig`와 `OWNER_EMAIL`을 본인 값으로 바꿔주세요.
2. Firebase Console에서 **Authentication → Google** 로그인 사용을 켜면, OWNER_EMAIL로 로그인한 사람만 **쓰기 가능**합니다. (기본: 모두 읽기 가능)
3. **Realtime Database** 생성 후 보안 규칙(guide 참고)을 적용하세요.
4. ZIP으로 압축하여 Vercel 대시보드에서 업로드하면 끝!

## 파일 구조
- `index.html` : 앱 본문 (Tailwind CDN, Firebase SDK 사용)
- `config.js` : 환경설정 (반드시 수정)
- `README_ko.md` : 이 파일

## 보안 규칙 예시
```
{
  "rules": {
    ".read": true,
    "schedules": {
      ".write": "auth.token.email === OWNER_EMAIL",
      ".read": true
    }
  }
}
```

> `OWNER_EMAIL`을 실제 이메일 문자열로 치환하세요.
