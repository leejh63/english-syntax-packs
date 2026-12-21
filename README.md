# 구문 분석 앱의 문장 저장소

구문 분석 앱이 읽어 가는 문장 파일을 둔다. 여기에 문장을 추가하고 앱에서 업데이트 확인을 누르면, 앱을 고치지 않고 문장이 늘어난다.

## 파일

- 레벨마다 파일 하나: `level-01.jsonl`부터 `level-12.jsonl`.
- 한 줄에 문장 하나를 JSON 객체로 적는다. 줄을 바꾸지 않고 한 줄에 다 적는다.
- 형식이 틀린 줄은 앱이 그 줄만 건너뛰고 이유를 보여 준다.

## 한 줄의 모양

```json
{"id":"L03-4","level":3,"text":"The results of the survey conducted earlier this year revealed several unexpected trends.","parse":"[S The results (of the survey (conducted earlier this year))] [V revealed] [O several unexpected trends].","ko":"올해 초 실시된 설문 조사의 결과는 예상치 못한 몇 가지 경향을 드러냈다.","chunks":[["The results","결과는"],["of the survey","설문 조사의"],["conducted earlier this year","올해 초 실시된"],["revealed","드러냈다"],["several unexpected trends.","예상치 못한 몇 가지 경향을"]],"points":["긴 주어","과거분사의 후치 수식"],"notes":["핵심어는 results다.","문장의 동사는 revealed 하나다.",""],"traps":[{"on":"conducted","as":"V","say":"conducted는 동사가 아니라 the survey를 꾸미는 과거분사다."}]}
```

필드의 뜻과 `parse` 표기는 앱 저장소의 `docs/NOTATION.md`에 있다.

## 문장을 추가할 때

1. `id`는 저장소 전체에서 하나뿐이어야 하고, 한 번 정하면 바꾸지 않는다. 진도가 `id`에 묶여 있다.
2. `parse`에서 괄호와 역할 기호를 지우면 `text`와 정확히 같아야 한다.
3. `notes`의 개수는 `parse`의 `[ ]` 개수와 같아야 한다.
4. 정답 구조를 아직 쓰지 못한 문장은 `id`, `level`, `text`만 적어 두어도 된다. 앱은 주석 대기로 분류하고 풀이에는 넣지 않는다.

## 넣지 않는 것

공개 저장소다. 직접 만든 문장만 넣는다. 교재나 논문에서 가져온 문장과 해설은 넣지 않는다. 그런 문장을 쓰게 되면 저장소를 비공개로 바꾸고 앱 설정에 읽기 전용 토큰을 넣는다.
