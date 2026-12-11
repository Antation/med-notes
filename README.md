# 의대 정리본 · med-notes

강의록·전사본·족보를 넣으면 **시험용 정리본**을 만들어 주는 Claude 스킬이에요.
족보에 나온 것, 교수님이 말로만 강조한 것, 강의록에만 있고 넘어간 것을 색으로 갈라 한 장의 표로 묶어요.

![예시 정리본 (지어낸 내용)](docs/example.png)

> 위 그림의 내용과 족보 번호는 모양을 보여 주려고 지어낸 것이에요.

## 색

| 색 | 뜻 |
|---|---|
| 🔴 빨강 | 족보·형성평가·종합퀴즈에 나온 내용. 옆에 노란 글씨로 `연도-번호` 태그 |
| 🔵 파랑 | 강의록에 없이 교수님이 말로만 설명한 것, 비유 |
| ⚫ 검정 | 나머지 |
| ⚪ 회색 | 강의록에는 있지만 교수님이 언급 안 하고 넘어간 부분 |
| 🟢 초록 | 족보에는 있지만 이번 강의록·전사본에는 없는 내용 |

정리본이 끝나면 새 쪽부터 그 단원 기출 문항이 통째로 실려요. 전체 규칙은 [common.md](skills/med-notes/references/common.md)에 있어요.

## 지금 있는 과목

| 과목 | 파일 |
|---|---|
| 병리학 | [pathology.md](skills/med-notes/references/subjects/pathology.md) |
| 약리학 | [pharmacology.md](skills/med-notes/references/subjects/pharmacology.md) |
| 미생물학 | [microbiology.md](skills/med-notes/references/subjects/microbiology.md) |

다른 과목은 공통 규칙으로 만들어져요. 과목 틀을 더해 주시면 다음 사람이 더 잘 써요([기여하기](CONTRIBUTING.md)).

## 설치

**Claude Code**

```
/plugin marketplace add Antation/med-notes
/plugin install med-notes@antation-med-notes
```

**Claude 앱(데스크톱·웹)**: [`skills/med-notes`](skills/med-notes) 폴더를 zip 으로 묶어 설정의 스킬 메뉴에서 올리면 돼요.

## 쓰는 법

강의록(PDF·PPT·사진), 전사본, 족보를 함께 주고 이렇게 말하면 돼요.

```
병리 림프종 단원 정리본 만들어줘
```

- 결과는 HTML 파일 하나예요. 브라우저에서 인쇄하면 A4 가로 PDF가 돼요.
- 전사본이 없으면 파랑·회색은 못 가르고, 족보가 없으면 빨강·초록 없이 만들어요.

**[Antation](https://antation.com)을 쓰면** 아이패드로 녹음·필기한 강의를 Claude가 바로 읽어요. 강의록·전사본·교수님 강조를 따로 넣지 않아도 돼요.

## 기여하기

규칙을 고치거나 새 과목을 더하는 PR 을 환영해요. [CONTRIBUTING.md](CONTRIBUTING.md)를 먼저 읽어 주세요.
**족보·강의록·전사본 원문은 올리지 마세요.** 이 저장소에는 규칙과 지어낸 예시만 둬요.

## 라이선스

MIT. Antation(Redelu)이 만들고 관리해요.

---

**English.** A Claude skill that turns Korean medical school lecture slides, lecture transcripts and past exam questions (*jokbo*) into color-coded exam notes. Rules are written in Korean. Contributions of new subject templates are welcome.
