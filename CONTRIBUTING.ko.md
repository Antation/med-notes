# 기여하기

[English](CONTRIBUTING.md) · **한국어**

누구나 PR 을 열 수 있어요. **모든 PR 은 Antation 팀의 심사 후 머지돼요.**

## 새 스킬 올리기

1. 이 저장소를 포크해요.
2. [`templates/plugin`](templates/plugin) 을 `plugins/<스킬 이름>/` 으로 복사해요. 이름은 영어 소문자와 `-` 만 (예: `anatomy-figures`, `jokbo-quiz`).
3. 채워요.
   - `.claude-plugin/plugin.json`: `name` 을 폴더 이름과 같게, `description` 은 한 문장.
   - `skills/<스킬 이름>/SKILL.md`: 스킬 본문. 이미 쓰던 스킬이 있으면 그 폴더를 통째로 넣어도 돼요.
   - `README.md`: 무엇을 만드는지, 쓰는 법, 지어낸 예시.
4. PR 을 열어요. **`marketplace.json` 과 루트 README 의 스킬 목록은 건드리지 않아도 돼요.** 머지할 때 Antation 팀이 넣어요.

### 심사 기준

- 의대 공부에 실제로 쓰는 결과물을 만드나요 (정리본, 문제, 암기 카드, 그림 정리 등).
- 이미 있는 스킬과 겹치면, 새 스킬보다 그 스킬을 고치는 쪽을 권할 수 있어요.
- SKILL.md 가 Claude 에게 분명하게 말하나요. "가능하면", "적절히" 대신 무엇을 하라는지.
- 스크립트·훅·MCP 서버가 들어 있으면 더 꼼꼼히 봐요. 밖으로 데이터를 보내거나, 묻지 않고 파일을 지우거나, 출처를 알 수 없는 걸 내려받는 코드는 합치지 않아요.

합쳐진 스킬은 `marketplace.json` 에 올라가 누구나 `/plugin install <스킬 이름>@med-notes` 로 깔 수 있어요.

## 기존 스킬 고치기

새 과목 틀, 규칙 수정, 모양 고치기 모두 환영해요. 각 스킬 폴더의 README 를 먼저 읽어 주세요.

- **table-notes** 에 과목을 더할 때: `plugins/table-notes/skills/table-notes/references/subjects/_template.md` 를 복사해 `<과목 영어 이름>.md` 로. 스킬 README 의 과목 표에도 한 줄.
- 색 뜻처럼 모든 사람의 결과가 바뀌는 큰 변경은 PR 전에 이슈로 먼저 이야기해 주세요.

## 올리면 안 되는 것

- **족보·강의록·전사본·형성평가 원문.** 학교와 교수님의 자료예요. 예시가 필요하면 지어내 주세요.
- 학교 이름, 교수님 실명처럼 누군지 알 수 있는 정보.
- 출처가 있는 그림(교과서·강의록 사진).
- 남이 만든 프롬프트·스킬을 허락 없이 옮긴 것.

## 언어

- 스킬 README 는 영어 `README.md` 와, 원하면 자기 언어판(`README.ko.md` 등)을 함께 둬요. 파일 맨 위에 서로 가는 링크를 달아요.
- `SKILL.md` 는 어느 언어로 써도 돼요. 대신 **결과물은 사용자가 쓰는 언어로** 만들라는 규칙을 꼭 넣어 주세요.
- `plugin.json` 의 `description` 은 영어로 먼저 쓰고, 필요하면 뒤에 자기 언어를 붙여요.

## 좋은 PR

- **왜** 필요한지 한두 줄. 실제로 써 보니 어땠는지.
- 결과를 보여 주는 지어낸 예시.
- PR 하나에 스킬 하나.

## 올리기 전에 직접 써 보기

Claude Code 에서 포크한 저장소를 바로 깔아 볼 수 있어요.

```
/plugin marketplace add ./
/plugin install <스킬 이름>@med-notes
```

아직 `marketplace.json` 에 없는 새 스킬은 `claude --plugin-dir plugins/<스킬 이름>` 으로 띄워 시험해요.

올라온 스킬은 MIT 라이선스로 공개된다는 데 동의하는 것으로 봐요.
