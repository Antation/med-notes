# 기여하기

정리본 규칙은 쓰는 사람이 많을수록 좋아져요. 누구나 PR 을 열 수 있고, 관리자가 읽어 보고 합쳐요.

## 올릴 수 있는 것

| 하고 싶은 것 | 고칠 파일 |
|---|---|
| 새 과목 틀 더하기 | [`_template.md`](skills/med-notes/references/subjects/_template.md)를 복사해 `subjects/<과목 영어 이름>.md` (예: `anatomy.md`, `internal-medicine.md`) |
| 과목 틀 고치기 | 그 과목 파일 |
| 모든 과목에 쓰는 규칙(색·글씨·표·태그) 고치기 | [`common.md`](skills/med-notes/references/common.md) |
| 정리본 모양(CSS) 고치기 | [`template.html`](skills/med-notes/assets/template.html) |
| 만드는 순서·점검 목록 고치기 | [`SKILL.md`](skills/med-notes/SKILL.md) |

새 과목을 더하면 README 의 「지금 있는 과목」 표에도 한 줄 넣어 주세요.

## 올리면 안 되는 것

- **족보·강의록·전사본·형성평가 원문.** 학교와 교수님의 자료예요. 예시가 필요하면 지어내 주세요.
- 학교 이름, 교수님 실명처럼 누군지 알 수 있는 정보.
- 출처가 있는 그림(교과서·강의록 사진).

이런 내용이 들어간 PR 은 합치지 않아요.

## 좋은 PR

- **왜** 바꾸는지 한두 줄. 실제로 정리본을 만들어 보니 어디가 불편했는지.
- 바뀐 결과를 보여 주는 지어낸 예시(전·후 한 줄씩이면 충분해요).
- 공통 규칙과 겹치는 말은 과목 파일에 다시 쓰지 않기. 그 과목에서 **다른 것**만 적어요.
- 규칙은 짧고 분명하게. "가능하면", "적절히" 같은 말 대신 무엇을 하라는지 적어요.

공통 규칙(색 뜻 등)을 크게 바꾸는 건 모든 사람의 정리본이 바뀌는 일이라, PR 전에 이슈로 먼저 이야기해 주세요.

## 직접 시험해 보기

Claude Code 에서 고친 저장소를 바로 써 볼 수 있어요.

```
/plugin marketplace add ./
/plugin install med-notes@antation-med-notes
```

예시 정리본 모양은 `skills/med-notes/assets/template.html` 을 브라우저로 열어 보면 돼요.
