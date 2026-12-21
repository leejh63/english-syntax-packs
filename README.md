# 구문 분석 앱의 문장 저장소

구문 분석 앱이 읽어 가는 문장 파일과 단어장 파일을 둔다. 여기에 문장을 추가하고 앱에서 업데이트 확인을 누르면, 앱을 고치지 않고 문장이 늘어난다.

## 문장 파일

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

## 단어장 파일

- 레벨마다 파일 하나: `vocab-01.jsonl`부터 `vocab-12.jsonl`. 한 줄에 항목 하나.
- 그 레벨의 문장에 실제로 나온 단어와 표현만 넣는다. 뜻은 그 문장에서 쓰인 뜻을 적는다.

```json
{"id":"V03-04","level":3,"kind":"phrase","term":"prevent A from ~ing","ko":"A가 ~하지 못하게 하다","from":"L03-2","in":"prevents us from"}
{"id":"V01-03","level":1,"kind":"word","term":"turn","pos":"동사","ko":"(어떤 상태로) 변하다, ~해지다","from":"L01-3","in":"turned","note":"turn + 형용사. turn cold: 추워지다"}
```

| 필드 | 필수 | 내용 |
|---|---|---|
| `id` | 예 | `V` + 레벨 두 자리 + `-` + 번호. 한 번 정하면 바꾸지 않는다. 새 항목은 파일 끝에 다음 번호로 붙인다. |
| `level` | 예 | 1부터 12. `from` 문장의 레벨과 같다. |
| `kind` | 예 | `word`는 단어, `phrase`는 구동사·관용 표현·문형. |
| `term` | 예 | 표제어. 단어는 기본형으로 적는다. 표현에서 바뀌는 자리는 `A`, `B`, `~`, `do`, `~ing`, `one's`로 적는다. |
| `pos` | `word`만 | 명사, 동사, 형용사, 부사, 전치사, 접속사 중 하나. |
| `ko` | 예 | 뜻. |
| `from` | 예 | 이 항목이 나온 문장의 `id`. |
| `in` | 아니오 | 그 문장에 적힌 형태. 대소문자까지 문장과 같아야 하고 구두점은 뺀다. 문장에서 단어가 떨어져 있으면 적지 않는다. |
| `note` | 아니오 | 쓰임새, 문장에서 달라진 형태. |

같은 레벨에 같은 `term`을 두 번 넣지 않는다. 품사가 다르면 따로 넣는다.

## 넣지 않는 것

공개 저장소다. 직접 만든 문장만 넣는다. 교재나 논문에서 가져온 문장과 해설은 넣지 않는다. 그런 문장을 쓰게 되면 저장소를 비공개로 바꾸고 앱 설정에 읽기 전용 토큰을 넣는다.
