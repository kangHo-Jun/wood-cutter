나무 재단 웹 프로그램 'wood-cutter'

===========================

1. 제작자 소개
2. 버전 히스토리
3. 파일, 폴더 구조
4. 구동 환경 
5. 프로그램 기능
6. minify 방법
7. 앱 실행시 나무 크기 기본값 설정 방법
8. 표준 나무크기 변경 방법

============================




1. 제작자 소개
이름 : 최현일
이메일 : casamia743@gmail.com
연락처 : 010-7209-9075
제작기간 : 2017.7.27 ~ 2017.8.8





2. 버전 히스토리
v1.0 - 2017.7 / 초기 버전
v1.1 - 2019.7 / 필수 조각 지정, 조각 마킹 번호 위치 적응형 조절 기능 추가
v1.2 - 2021.10 / 옵션 정리, 전단컷팅 값, 커팃 기준, 금액 기준 (수정자, 김부경)






3. 파일, 폴더 구조

wood-cutter/
├── README.txt
├── app.min.js                        : compiled app script 
├── index.html                        : app main view
├── src/
|   ├── app.js                        : app script source file  /* 중요. 서버에 업로드하지 말것 */
├── js/
|   ├── konva.min.js                  : open source library, MIT license
|   ├── detect-browser.js
|   ├── alertify.js                   : open source library, MIT license
|   ├── classlist.min.js              : polyfill
|   ├── polyfill.js                   : polyfill
|   └── object-assign-auto.min.js     : polyfill
└── css/
    ├── style.css                     : app style file
    ├── icon-font/ 
    └── alertify.css                  : alertify css file

* 서버에 프로그램을 올릴때 src/ 폴더는 반드시 빼놓고 올려야 합니다. 혹 올린다고 해도 src/ 폴더에 대한 static 파일 접근은 막아놓아야 합니다. 그냥 올리지 않는게 제일 안전. 







4. 구동환경 : HTML5 를 지원하는 웹 브라우저

크롬 : 버전 50 이상
파이어폭스 : 버전 38까지 호환성 확인 
인터넷 익스플로러 : 버전 9까지 호환성 확인







5. 프로그램 기능

1) 좌측 메뉴
- 나무 크기 변경 (가로, 세로, 두께, 전단컷팅)
- 두께별 재단비, 전단컷팅 설명 팝업창
- 확대, 축소, 이동, 초기화
- 이미지 파일로 저장, 모두 이미지 파일로 저장
- 이미지 파일 저장시 상단에 목취도 정보 태그 출력
- 도움말 창
- 총 재단 비용 자동 계산, 재단비용 계산표 출력
- 목취도 추가, 삭제, 변경, 목록 보기
- 목취도 장수 입력

2) 본문 상단
- 표준 나무 크기 선택
- 현재 컷팅수, 재단비 자동 계산
- 목취도 이름 표시, 변경 버튼

3) 목취도 화면 (html5 canvas)
- 마우스 클릭시 메뉴 노출(컷팅 생성 메뉴, 컷팅 편집 메뉴)
- 컷팅 생성 메뉴 : 나무 위에서 마우스 클릭
- 컷팅 편집 메뉴 :  컷팅 위에서 마우스 클릭 (컷팅 고정됨)
- 컷팅 생성 메뉴 항목
  > 가로컷팅, 세로컷팅 : 현재 마우스가 클릭한 점을 기준으로 컷팅 생성
  > 가로분할, 세로분할 : 사용자가 입력한 숫자에 따라서 컷팅 자동 생성
- 컷팅 편집 메뉴 항목
  > 컷팅 삭제 : 현재 선택된 컷팅 삭제
- 컷팅 이동 
  > 마우스 드래그 이동 : 컷팅에 마우스 올린 후 드래그
  > 키보드 이동 : 컷팅 선택된 상태에서 키보드 화살표 입력
- 나무 색깔 반투명 (투명도 0.7) 
- 모서리 길이에 따라서 라벨 크기 자동 조정
- 모서리 최소 길이 20 제한
- 마우스 위치에 따라 현재 위치의 나무, 컷팅 자동 색깔 강조.





6. minify 방법
src/app.js 파일 수정 발생시 minify하여 app.min.js 파일을 업데이트하셔야 합니다. 인터넷에서 minify를 할 수 있는 툴들이 많이 있는데 google 의 closuer compiler 를 사용하여 minify하는 것을 추천합니다.

1. google closure compiler 의 온라인 사이트  http://closure-compiler.appspot.com/home 을 엽니다.
2. 좌측 소스코드 부분에서 미리 입력되어 있는 내용들을 지웁니다. (필요 없는 부분)
3. src/app.js 파일을 모두 복사하여 좌측 화면 소스 코드 부분에 붙여넣기 합니다.
4. 소스코드 상단에서 Optimization 옵션이 Simple 로 되어있는것을 확인합니다.
5. Compile 버튼을 누릅니다.
6. 우측에 나온 Compiled Code 내용을 복사합니다.
7. app.min.js 에 있는 기존 내용을 지우고 compiled code 를 붙여넣기 합니다. (끝)





7. 앱 실행시 나무 크기 기본값 설정 방법
query parameter 로 width, height, thickness 를 지정해주면 가로 세로 두께의 기본값을 설정할수있습니다.
예) http://localhost/index.html?width=2500&height=800&thickness=20 
 => 나무 크기를 가로 2500, 세로 800, 두께 20을 기본값으로 하여 앱 실행





8. 표준 나무크기 변경 방법
index.html -> line 178 을 보면 "표준 나무크기 선택" 버튼과 연관된 dropdown-menu 가 있습니다.
거기서 원하는 만큼 li 태그를 만들어주면 됩니다.


