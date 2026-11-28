# 광신컴퓨터조각 홈페이지 (kwangshinplate)

GitHub Pages로 공개하는 정적 홈페이지입니다. 로그인·서버 기능 없이 이 폴더의 파일만으로 동작합니다.

## 폴더 구성

```
index.html                  홈페이지 본문 (v60 디자인 그대로)
images/                     사진 파일
video/kwangshin-intro.mp4   회사소개(ABOUT US) 영상
.nojekyll                   GitHub 설정용 빈 파일 (안 보여도 괜찮음)
README.md                   이 안내서
```

---

## 1. 처음 올리기

1. github.com 가입 (아이디는 임시 주소에 들어갑니다. 예: `아이디.github.io`)
2. 오른쪽 위 **+ → New repository**
   - Repository name: `kwangshinplate`
   - **Public** 선택 (무료 GitHub Pages는 공개 저장소만 가능)
   - Create repository
3. 새 저장소 화면의 **uploading an existing file** 클릭 → 이 폴더 안의 내용(index.html, images 폴더, video 폴더, README.md)을 한꺼번에 끌어다 놓기 → 아래 **Commit changes**
4. 저장소 **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, 폴더: **/(root)** → Save
5. 1~2분 뒤 같은 화면 위쪽에 임시 주소가 표시됩니다.
   `https://아이디.github.io/kwangshinplate/`

## 2. 임시 주소로 최종 점검 (도메인 구매 전)

- [ ] PC·휴대폰에서 화면이 정상으로 보이는지
- [ ] 회사소개 영상이 소리 없이 자동 재생·반복되는지
- [ ] 휴대폰에서 TEL 031-479-2650 터치 시 전화 연결
- [ ] 제작 문의 → Gmail / 네이버 / 기본 메일 앱이 열리고 내용이 채워지는지
- [ ] 그렇게 보낸 메일(도면 첨부 포함)이 kwangshin4150@hanmail.net 으로 들어오는지
- [ ] 사진 클릭 확대·닫기
- [ ] 고객사 로고·제작 사례 사진 공개 허락 확인

※ 제작 문의는 고객의 메일 앱을 열어 주는 방식입니다. 도면 파일은 고객이 메일 창에서 직접 첨부합니다.

## 3. 도메인 연결 (kwangshinplate.co.kr, 마지막 단계)

> 도메인을 사기 전에는 아래 작업을 하지 마세요. 먼저 입력하면 임시 주소 접속이 안 될 수 있습니다.

1. 가비아에서 `kwangshinplate.co.kr` 구매 (자동 연장 켜 두기)
2. 가비아 **DNS 관리**에서 레코드 추가

   | 타입 | 호스트 | 값 |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | `아이디.github.io.` |

3. GitHub 저장소 **Settings → Pages → Custom domain**에 `kwangshinplate.co.kr` 입력 → Save
   (저장소에 CNAME 파일이 자동으로 생깁니다. 지우지 마세요.)
4. DNS 확인이 끝나면(몇 분~최대 하루) **Enforce HTTPS** 체크
5. `https://kwangshinplate.co.kr` 접속 확인

---

## 4. 사진 바꾸기 (코드 수정 없음)

**같은 파일명, 같은 확장자**의 새 사진을 올리면 됩니다.
저장소에서 `images` 폴더 → **Add file → Upload files** → 새 파일을 끌어다 놓기 → Commit.
같은 이름이 있으면 자동으로 덮어씁니다. 1~2분 뒤 반영되며, 바로 안 바뀌어 보이면 Ctrl+F5(새로고침)를 누르세요.

| 파일명 | 홈페이지 위치 |
|---|---|
| hero-cnc.png | 첫 화면 큰 사진 |
| hero-video-poster.png | 첫 화면 사선 영상 영역 배경 |
| material-aluminum.png | 제작품목 – 알루미늄 명판 |
| material-acrylic.png | 제작품목 – 아크릴 명판 |
| service-01-letters-1.jpg / -2.jpg | 주요 가공 서비스 01 글자·숫자 조각 |
| service-02-logo-1.jpg / -2.jpg | 02 로고·기호 조각 |
| service-03-paint-1.jpg / -2.jpg | 03 페인트 색상 충진 |
| service-04-holes-1.jpg / -2.png | 04 구멍 가공 |
| work-01.png ~ work-06.png | 작업사례(포트폴리오) 1~6번 |
| about-video-poster.jpg | 회사소개 영상이 재생되기 전 보이는 첫 화면 |
| og-image.jpg | 카카오톡·문자로 주소를 보낼 때 뜨는 미리보기 사진 (1200×630) |
| favicon-32.png, apple-touch-icon.png, icon-512.png | 브라우저 탭·휴대폰 홈 화면 아이콘 (맨 위의 favicon.ico와 함께) |

- 확장자가 다르면(예: .png 자리에 .jpg) 표시되지 않습니다. 형식을 맞춰 주세요.
- 사진 비율이 크게 다르면 칸 안에서 여백이 달라질 수 있습니다. 기존 사진과 비슷한 비율을 권장합니다.
- 작업사례를 **7번 이상 추가**하려면 index.html 수정이 필요합니다.

## 5. 회사소개 영상 바꾸기

- 파일명: `video/kwangshin-intro.mp4` 그대로 덮어쓰기
- 권장 사양: MP4(H.264), 5:4 비율(1500×1200), 30fps, 소리 없음, 10MB 이하
- 영상을 바꾸면 `images/about-video-poster.jpg`(첫 프레임)도 함께 바꾸는 것이 좋습니다.
- GitHub는 한 파일 100MB를 넘으면 올라가지 않습니다. 고화질 보관용 원본은 올리지 마세요.

## 카카오톡 미리보기

- 미리보기 사진 주소가 `https://kwangshinplate.co.kr/`로 되어 있어서, **도메인 연결 후**부터 카카오톡 미리보기에 사진이 뜹니다.
- 미리보기가 예전 모습으로 나오면 카카오 공유 디버거(developers.kakao.com/tool/debugger/sharing)에서 주소를 넣고 **캐시 초기화**를 누르세요.
- 도메인을 바꾸게 되면 index.html 안의 `kwangshinplate.co.kr` 글자를 새 주소로 모두 바꿔 주세요.

## 주의

- 저장소는 공개(Public)라서 누구나 파일을 볼 수 있습니다. 고객 도면, 비공개 사진, 개인정보는 올리지 마세요.
- 글꼴(Pretendard, Outfit)은 인터넷에서 불러옵니다. 인터넷이 연결된 상태에서 정상으로 보입니다.
