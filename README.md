# AI와 함께 만드는 교실 속 웹앱 · 연수 안내 페이지

교원 연수 참가자가 처음 여는 안내 페이지입니다(GitHub Pages).
연수 웹앱 자체는 Google Apps Script에서 실행되며, 코드는 별도의 비공개 저장소에서 관리합니다.

## 주소 설정

`config.js`를 열고 연필(✎) 아이콘을 누른 뒤 `appUrl: ''` 따옴표 안에 Apps Script 웹앱 주소(`https://script.google.com/…/exec`)를 붙여 넣고 **Commit changes**를 누릅니다. 일시·장소·강사명도 같은 파일에서 고칩니다.

- 비밀번호나 참여 코드는 절대 넣지 마세요. 이 저장소는 공개입니다.
- 반영까지 1~2분 걸릴 수 있습니다.

## 주소

| 주소 | 용도 |
|---|---|
| `https://gdragonsam.github.io/webapp-lecture-guide/` | 안내 페이지 (QR·인쇄물) |
| `https://gdragonsam.github.io/webapp-lecture-guide/go/` | 웹앱으로 바로 이동 |

`qr.js`는 비공개 코드 저장소의 `scripts/build_github.py`가 웹앱의 QR 생성기에서 자동으로 만든 파일입니다.
