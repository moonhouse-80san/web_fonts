# Web Fonts 애드온 1.9

웹폰트와 아이콘 폰트, 문하우스의 Sexy Button을 한 번에 불러오는 애드온입니다.

| 항목 | 내용 |
| --- | --- |
| 종류 | 애드온 (Rhymix 2.x / XE 1.8) |
| 버전 | 1.9 (2024-05-12) |
| 설치 경로 | `/addons/web_fonts` |
| 자료실 | https://moonhouse.co.kr/xemy/395931 |
| 적용 예 | https://moonhouse.co.kr/qa |
| 저작자 | 80san (문하우스) |
| 라이선스 | MIT |

## 설치

1. 압축을 풀어 `web_fonts` 폴더를 **`/addons/web_fonts`** 에 업로드합니다.
2. 관리자 > 애드온에서 **Web Fonts** 를 찾아 **활성화**합니다.
3. 애드온 설정에서 사이트에 쓸 폰트·아이콘을 고릅니다. (기본은 모두 "적용 안함")
4. 관리자 > 캐시파일 재생성. (애드온 설정을 바꾼 뒤에도 캐시를 지워야 반영됩니다)

## 제공 항목

### 아이콘 폰트

| 항목 | 내부 링크 | 외부 링크(CDN) |
| --- | --- | --- |
| XEIcon | – | 사용 |
| Font Awesome 6.1.1 | 사용 | – |
| Font Awesome 6.5.2 | – | 사용 |
| Remix Icon | 사용 | 사용 |
| Google Material Icons | – | 사용 |

### 웹폰트

| 항목 | 내부 링크 | 외부 링크 |
| --- | --- | --- |
| 나눔고딕 (NanumGothic) | 사용 | 사용 |
| 나눔바른고딕 (NanumBarunGothic) | – | 사용 |
| 나눔펜 (NanumPen) | – | 사용 |
| Noto Sans KR | – | 사용 |
| 나눔스퀘어 네오 (NanumSquareNeo) | – | 사용 |

### 그 밖의 기능

| 항목 | 설명 |
| --- | --- |
| Sexy Button | 문하우스 전용 버튼 클래스 (아래 표 참고) |
| Tag counter | 태그 입력 글자수 표시 |
| 색상 랜덤 | 클래스에 지정한 색을 무작위로 바꿔 줌 |

## Sexy Button 사용법

버튼에 클래스를 붙이면 색·크기가 적용됩니다. Font Awesome 아이콘과 함께 쓰도록 만들었습니다.

```html
<a href="#" class="sbtn sbtn-blue">기본 버튼</a>
<a href="#" class="sbtn sbtn-red sbtn_small">작은 버튼</a>
<a href="#" class="sbtn sbtn-green sbtn_mini">미니 버튼</a>
```

| 구분 | 클래스 |
| --- | --- |
| 크기 | 기본 / `sbtn_small` / `sbtn_mini` |
| 색상 (9종) | `sbtn-blue`, `sbtn-sky`, `sbtn-green`, `sbtn-purple`, `sbtn-orange`, `sbtn-red`, `sbtn-yellow`, `sbtn-dark`, `sbtn-white` |
| 보조 | 버튼 안에 링크(`.sbtna`)를 넣으면 글자색을 버튼에 맞춰 줍니다. |

> V1.4에서 XE 기본 버튼 클래스와 충돌해 이름이 바뀌었습니다. `button_` → `sbtn_`, `button-` → `sbtn-` 로 바꿔 쓰세요. (예: `button_small button-red` → `sbtn_small sbtn-red`)

## Noto Sans KR 주소 변경 안내

기존에 쓰던 `ebay.co.kr` 제공 주소가 막혔습니다. 구글 폰트 주소로 바꿔 주세요.

`/addons/web_fonts/web_fonts.addon.php` 파일에서:

```php
if( $addon_info->noto_use == 'enable' ) {
    Context::addCSSFile('///fonts.googleapis.com/earlyaccess/notosanskr.css');
}
```

## 변경 이력

- **1.9** (2024-05-12) — 나눔스퀘어 네오 외부 링크 추가(https://moonhouse.co.kr/xetip/590732), Font Awesome 6.5.2 외부 링크, Noto Sans KR 주소를 구글로 수정
- **1.8** (2022-03-29) — Font Awesome 6.1.1
- **1.7.1** (2021-08-29) — sky 색상 추가(총 10색, SketchBook5 MH에서 10색 필요)
- **1.7** (2020-11-23) — Font Awesome 5.15.1, Noto Sans Korean 외부 파일 추가
- **1.6** (2019-12-18) — Font Awesome 5.12.0, Sexy Button dark/white 추가(총 9색), mini 크기 추가(총 3크기)
- **1.5** (2018-10-29) — Font Awesome 5.4.2, 4/5 통합
- **1.4** — Sexy Button 클래스가 XE 기본 button과 충돌해 `sbtn_` 계열로 변경
- **1.3.1 / 1.3** — Font Awesome 5.0.2, 4.7.0 아이콘 누락 해결, 나눔고딕 내·외부 구분
- **1.2** — Font Awesome 4.7.0, 내부/외부 선택
- **1.0** — 최초 배포 (Font Awesome 4.5.0, Sexy Button 추가)

## 주의 사항

- 애드온은 **사이트 전체**에 적용됩니다. 내부 링크와 외부 링크(CDN)를 같은 항목에 동시에 켜면 CSS가 두 번 로드되어 충돌할 수 있으니 하나만 켜세요.
- 외부 링크(CDN)는 방문자 위치에 따라 로딩이 느리거나 차단될 수 있습니다. 국내 방문자 위주면 내부 링크를 쓰는 편이 안정적입니다.
- `web_fonts` 애드온은 **SketchBook5 MH 스킨, 출석부 pr_stamp 스킨, board_extend 모듈** 등의 버튼·아이콘 표시에 필요합니다. 이들을 쓴다면 Sexy Button과 Font Awesome을 켜 두세요.
- 폰트를 여러 종류 켜면 첫 로딩이 느려집니다. 사이트에서 실제로 쓰는 것만 켜세요.
- 원본 web_fonts의 MIT 라이선스를 따릅니다.
