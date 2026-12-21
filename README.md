# 앤플러스팜 | 앤플러스팜 CNS 회사 선택 페이지

두 회사를 좌우(PC) / 상하(모바일)로 나눠 보여주는 정적 랜딩 페이지입니다. 빌드 과정이 없고 HTML 파일만 있으면 됩니다.

## 파일
- `index.html` : 페이지 본문 (이미지가 파일 안에 포함되어 있습니다)
- `config.js`  : A사 / B사 바로가기 주소 설정
- `.nojekyll`  : GitHub Pages가 파일을 그대로 서비스하도록 하는 빈 파일

## 바로가기 주소 수정
`config.js` 의 `url` 값만 바꾸고 커밋하면 됩니다.

```js
window.SITE_LINKS = {
  a: { url: "https://...", newTab: false },
  b: { url: "https://...", newTab: true }
};
```

현재 B사 주소는 임시값(비공개 Claude 채팅 주소)입니다. 공개 전에 실제 주소로 바꿔 주세요.

## GitHub Pages로 올리기
1. 새 저장소를 만들고 이 폴더의 파일을 모두 올립니다.
2. 저장소 Settings > Pages 에서 Source 를 `Deploy from a branch`, Branch 를 `main` / `(root)` 로 지정합니다.
3. 잠시 뒤 `https://<계정>.github.io/<저장소>/` 로 열립니다.

## 올리기 전 확인
- 배경 사진(`A배경`, `B배경`)에 스톡 사진 워터마크가 보입니다. 공개 전에 라이선스가 있는 워터마크 없는 이미지로 교체하세요.
- 글꼴(Inter, Noto Sans KR)은 Google Fonts에서 불러옵니다.
