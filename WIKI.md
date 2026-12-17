# 칼렙의 레시피 위키 — 운영 규칙

개인 LLM Wiki와 완전히 별도인 레시피 전용 위키다. 별도 GitHub 비공개 저장소와 별도 Muse 공간(Space)으로 운영한다.

## 원칙

- **Markdown 파일이 원본(source of truth)이다.** Muse 공간은 뷰어이자 거울(mirror)이다.
- **Obsidian 호환을 유지한다.** `[[위키링크]]`, YAML frontmatter, 일반 Markdown만 사용한다. 이 폴더를 그대로 Obsidian 볼트로 열 수 있어야 한다.
- **원본은 수정하지 않는다.** `raw/` 아래 파일은 읽기 전용으로 취급한다. 정정·해석은 `wiki/` 페이지에 기록한다.
- **출처를 항상 남긴다.** 모든 레시피 페이지에는 출처 링크와 작성자를 기록한다.
- **모든 레시피는 동등하다.** 출처별 상위 항목·그룹으로 나누지 않고 허브와 인덱스의 같은 목록에 둔다. 출처 표기는 각 페이지 안에만 남긴다.

## 구조

```text
recipe-wiki/
├── raw/            # 원본 자료 (수정 금지)
│   ├── inbox/      # 아직 분류하지 않은 자료
│   ├── articles/   # 웹 글
│   ├── notes/      # 레시피 원본 기록
│   └── assets/     # 이미지 등 첨부
├── wiki/           # LLM이 작성·유지하는 페이지
│   ├── index.md    # 전체 목록 (모든 작업 후 갱신)
│   ├── log.md      # 작업 기록 (append-only)
│   ├── overview.md # 위키 전체 개요
│   └── recipes/    # 레시피 페이지와 허브 [[레시피 위키]]
├── outputs/        # 산출물
└── WIKI.md         # 이 규칙 문서
```

## 페이지 형식

```yaml
---
title: 페이지 제목
type: recipe | overview
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - raw/notes/파일명.md
tags: []
aliases: []
status: draft | active | stale
---
```

## 레시피 ingest 절차

1. 레시피 출처(릴스, 글, 메모 등)의 원본 기록을 `raw/notes/YYYY-MM-DD-제목-레시피.md`에 보존한다. 재료·조리법은 사실 정보로 정리하고 원문 문장을 복붙하지 않는다.
2. 위키 페이지는 `wiki/recipes/제목.md`에 두고 frontmatter `type: recipe`로 표시한다. 재료 표, 조리 단계, 시간/온도 요약, 출처 링크, 태그(상황·조리법·주재료)를 담는다.
3. 만들어 본 결과(맛, 시간, 분량 조절)는 해당 레시피 페이지 메모에 기록한다.
4. 허브 [[레시피 위키]] 목록, `wiki/index.md`, `wiki/log.md`를 갱신한다.
5. 카드 이미지를 함께 등록한다. 양식·생성·검증 규칙은 커스텀 스킬 `recipe-card`(~/workspace/custom-skills/recipe-card/)를 따른다. 카드 이미지는 SVG로 만들고(A4 비율 최소, 긴 레시피는 세로 확장, 글자 넘침 금지) `raw/assets/YYYY-MM-DD-제목-카드.svg`에 저장해 페이지에 `![[파일명.svg]]`으로 임베드한다. SVG는 텍스트 파일이라 GitHub 푸시에 함께 포함한다.
6. 레시피 위키 공간에 동기화하고, GitHub 저장소에도 반영한다.

## 동기화 (Obsidian / GitHub)

- 이 폴더 자체가 Obsidian 볼트다.
- GitHub 비공개 저장소 `mc01000/recipe-wiki`가 중심 저장소다. 저장소 루트 = 이 폴더.
- 양쪽에서 수정할 수 있으므로 동기화 전후 충돌 여부를 확인하고 한쪽을 임의로 덮어쓰지 않는다.
