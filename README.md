# 한입급식

학교와 날짜를 선택해 급식 메뉴와 알레르기 정보를 확인하는 정적 웹사이트입니다. 나이스 교육정보 개방 포털의 데이터를 사용합니다.

## GitHub Pages 배포

1. 새 GitHub 저장소를 만듭니다. 저장소 이름은 `hanip-geupsik`을 예로 들 수 있습니다.
2. 이 폴더 **안의** `index.html`, `.nojekyll`, `README.md`, `assets/`를 저장소 최상위에 올리고 `main` 브랜치에 커밋합니다. `assets/` 폴더와 그 안의 이미지 및 음악 파일을 함께 올립니다.
3. **Settings → Pages**의 **Build and deployment**에서 **Deploy from a branch**를 선택합니다.
4. 브랜치는 `main`, 폴더는 `/(root)`를 선택하고 **Save**를 누릅니다.
5. 배포가 끝나면 **Settings → Pages**에서 공개 주소를 확인합니다.

[GitHub Pages 게시 소스 안내](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 배포 후 확인

- 상단에 캐릭터 스티커가 표시되는지 확인하고 **배경음악 켜기**를 눌러 재생을 확인합니다.
- **예시 식단 보기**로 메뉴와 알레르기 표시를 확인합니다. 실제 급식은 학교를 검색해 선택한 뒤 날짜를 지정하고 **급식 조회**를 누릅니다.
- 실제 조회에는 인터넷 연결이 필요합니다. 필요하면 페이지의 **나이스 API 인증키** 입력란을 사용하고 키는 저장소에 올리지 마세요.
