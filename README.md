# sinabrain-workspace

AI와 함께 일한 내용을 노트로 쌓아 두고, 업무마다 담당을 나눠 이어서 일하는 **AI 업무 OS 폴더**입니다.
[sinabrose/sinabrain](https://github.com/sinabrose/sinabrain)의 규칙(v15)을 그대로 설치했습니다.

- 대화창을 닫아도 결정 사항·수치·업무 방법이 이 폴더의 노트에 남고, 다음 대화의 AI가 그것을 읽고 이어서 일합니다.
- 대화창마다 담당 하나가 업무 하나를 맡고, 담당마다 담당 노트(`personas/`)와 현황판인 허브 노트(`hubs/`)를 둡니다.
- 담당끼리는 결과를 사람이 복사해 넘기지 않고, 열려 있는 대화창에는 메시지로, 닫혀 있으면 `letters/` 편지함으로 업무를 인계합니다.

## 시작하는 방법

1. 이 저장소를 내려받아 폴더를 연다.

   ```
   git clone https://github.com/miracle2617/sinabrain-workspace.git
   ```

2. 클로드 코드(Claude Code)나 코덱스(Codex)에서 그 폴더를 작업 위치로 연다.
   `CLAUDE.md`와 `AGENTS.md`는 두 도구가 폴더를 열 때마다 자동으로 읽는 규칙 파일이며, 내용은 서로 같습니다.
3. 대화창 첫 메시지에 담당 이름을 붙여 말한다.

   ```
   매출 담당으로 일해줘
   ```

   담당이 없으면 AI가 먼저 묻습니다. 담당이 정해지면 `personas/`의 담당 노트와 `hubs/`의 허브 노트를 읽고, 없으면 만듭니다.

## 폴더

| 경로 | 쓰임 |
|---|---|
| `CLAUDE.md` · `AGENTS.md` | 규칙 원문(클로드 코드 · 코덱스가 자동으로 읽음) |
| `notes/` | 노트. 한 노트에 한 주제, 맨 위에 머리말(type · area · status · updated) |
| `personas/` | 담당 노트. 역할 · 목적 · 담당 업무 · 그 담당만의 원칙 |
| `hubs/` | 담당 허브 노트. 담당 범위, 진행 중인 업무, «미룬 일» 표, 노트 링크 |
| `letters/` | 담당끼리 주고받는 편지함. 파일 이름이 곧 수신 주소 |
| `inbox/` | 담당이 아직 정해지지 않은 노트 |
| `assets/` | 원본 자료(PDF · 사진 · 문서). 받은 그대로 두고 노트에서 링크 |
| `assets/installed-pieces/` | 설치한 조각의 규칙 원문(다음 갱신 때 손댄 곳을 견주는 기준) |
| `archive/` | 보관으로 바꾼 완료 업무 노트, 이전 상태 |

## 노트 머리말

```yaml
---
type: 개념 / 방법 / 절차 / 문제해결 / 자료 / 기록 가운데 하나
area: 담당 이름
status: 진행 중 / 완료 / 보관 가운데 하나
updated: YYYY-MM-DD
---
```

## 출처

- 조각: [sinabrose/sinabrain](https://github.com/sinabrose/sinabrain) · [소개 페이지](https://sinabrose.com/sinabrain/)
- 설치한 판: sinabrain v15 (2026-12-15), 설치 기록은 [`notes/installed-pieces.md`](notes/installed-pieces.md)
- 규칙 원문: [`assets/installed-pieces/sinabrain.md`](assets/installed-pieces/sinabrain.md)
- 라이선스: 원 저장소의 조각은 MIT + Commons Clause로 공개되어 있습니다.
