<p align="center"><img src=".github/assets/banner.png" alt="Antation Plugin OSS" width="100%"></p>

# 의대생을 위한 정리 노트 스킬 · med-notes

의대 시험공부용 정리 노트를 만들어 주는 Claude 스킬 모음이에요.
강의록·전사본·족보를 넣으면 시험에 맞춘 정리본이 나와요.

[Antation Plugin OSS](https://github.com/Antation) 의 첫 저장소예요. **자기만의 정리 방식이 있다면 스킬로 만들어 PR 로 올려 주세요.** Antation 팀이 심사한 뒤 머지하고, 머지된 스킬은 누구나 설치할 수 있게 공개해요.

## 스킬 목록

| 스킬 | 만드는 것 | 만든 사람 |
|---|---|---|
| [table-notes](plugins/table-notes) | 족보 출제·교수님 강조·강의록에만 있는 내용을 색으로 가른 표 정리본 (병리·약리·미생물 틀 포함) | Antation |

## 설치

**Claude Code**

```
/plugin marketplace add Antation/med-notes
/plugin install table-notes@med-notes
```

다른 스킬도 `/plugin install <스킬 이름>@med-notes` 로 깔면 돼요.

**Claude 앱(데스크톱·웹)**: 원하는 스킬의 `plugins/<스킬>/skills/<스킬>` 폴더를 zip 으로 묶어 설정의 스킬 메뉴에서 올리면 돼요.

## 스킬 올리기

1. 이 저장소를 포크해요.
2. [`templates/plugin`](templates/plugin) 을 `plugins/<내 스킬 이름>/` 으로 복사해 채워요.
3. PR 을 열어요. 이미 쓰던 스킬이 있다면 그 폴더를 그대로 넣어도 돼요.

**PR 은 Antation 팀의 심사 후 머지돼요.** 머지되면 스킬 목록과 설치 목록에 올라가요. 자세한 기준은 [CONTRIBUTING.md](CONTRIBUTING.md)에 있어요.
기존 스킬을 고치는 PR(새 과목 틀, 규칙 수정)도 환영해요.

**족보·강의록·전사본 원문은 올리지 마세요.** 이 저장소에는 스킬과 지어낸 예시만 둬요.

## Antation 과 함께 쓰기

[Antation](https://antation.com)을 쓰면 아이패드로 녹음·필기한 강의를 Claude 가 바로 읽어요. 강의록·전사본·교수님 강조를 따로 넣지 않아도 스킬이 거기서 자료를 가져와요.

## 라이선스

MIT. 올라온 스킬도 MIT 로 공개돼요. Antation 팀(Redelu)이 관리해요.

---

**English.** A collection of Claude skills for Korean medical students: exam notes built from lecture slides, transcripts and past exam questions (*jokbo*). Send your own note-making skill as a pull request; reviewed skills are added to the marketplace.
