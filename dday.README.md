# dday.json (기본 기념일)

`https://dhsthdwjd.github.io/worldwall/dday.json` 에 올리는 파일의 원본. moreapp.json과 같은 worldwall 저장소에 둔다.

## 구조
- `people.<태그>.events[]`: 사람·그룹별 기념일
  - `id`: 태그 안에서 겹치지 않는 영문 id. 앱은 `태그/id`로 구분해 사용자가 끈 설정을 기억하므로 **한 번 정하면 바꾸지 않는다**.
  - `title.ko`, `title.en`: 한국어 기기는 ko, 그 외는 en(없으면 ko).
  - `y`(선택), `m`, `d`: 날짜. 생일·데뷔처럼 매년 돌아오면 `repeat: "yearly"`, 한 번뿐인 날은 `repeat: "none"`(이때 `y` 필수).
- `apps.<패키지명>`: 그 앱이 보여 줄 태그 목록. `svt_*`처럼 끝에 `*`를 붙이면 그 접두사의 태그를 모두 가져온다(그룹 앱).

## 주의
- JSON 문법이 틀리면 해당 파일 전체를 못 읽는다. 올리기 전에 `python3 -m json.tool dday.json`으로 확인.
- 앱은 ETag로 바뀌었을 때만 다시 받는다.
