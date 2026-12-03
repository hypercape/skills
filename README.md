# Hypercape Skills

하이퍼케이프(Hypercape)가 업무에 쓰는 AI 에이전트 스킬 모음입니다. 누구나 가져다 쓸 수 있도록 공개하고, 하이퍼케이프가 계속 유지보수합니다.

A collection of agent skills that Hypercape uses at work, published for anyone to use.

## 스킬 목록

| 스킬 | 하는 일 |
|---|---|
| [document-design](skills/document-design/SKILL.md) | 새 문서를 흑백, Helvetica, 간결한 인쇄물 느낌, 합니다체로 만듭니다. 참고 문서를 올리면 그 문서의 여백, 글자 크기, 제목, 표, 페이지 구성을 새 문서에 적용합니다. |
| [source-verified-notes](skills/source-verified-notes/SKILL.md) | 지식 저장소에 전해 들은 사실을 기록하기 전에 원본에서 직접 확인한 것만 남깁니다. 계속 바뀌는 값은 저장하지 않고 확인 경로만 적습니다. |
| [launch-evidence-timeline](skills/launch-evidence-timeline/SKILL.md) | 파트너나 판매 채널의 첫 접촉부터 공개 오픈까지를 날짜마다 원문 링크가 붙은 연표 발표자료로 만듭니다. 확인하지 못한 시점은 미확인으로 남깁니다. |
| [work-handoff-brief](skills/work-handoff-brief/SKILL.md) | 내 담당이 아닌 일을 맞는 담당자에게 넘길 때 목표, 범위, 하지 말 것, 자료 위치, 끝났다고 볼 증거를 한 메시지에 적고 끝까지 추적합니다. |
| [change-review-report](skills/change-review-report/SKILL.md) | 변경 요청을 고정된 시점에서 검토해 판정과 근거를 보고합니다. 직접 확인한 것과 작성자 보고에 의존한 것을 구분하고 이전 지적의 해소 여부를 마감합니다. |
| [customer-inquiry-handoff](skills/customer-inquiry-handoff/SKILL.md) | 고객이나 거래처의 문의를 원문 위치와 확인 질문이 담긴 묶음으로 만들어 담당자에게 넘깁니다. 개인정보와 결제 정보는 옮기지 않고 위치만 알립니다. |

## 사용법

스킬 하나는 폴더 하나이고, 폴더 안의 `SKILL.md`가 스킬 본문입니다.

- **Claude Code**: 쓰려는 스킬 폴더를 `~/.claude/skills/`(모든 프로젝트) 또는 프로젝트의 `.claude/skills/`에 복사합니다.

  ```bash
  git clone https://github.com/hypercape/skills.git
  mkdir -p ~/.claude/skills
  cp -R skills/skills/document-design ~/.claude/skills/
  ```

- **다른 에이전트나 채팅 도구**: `SKILL.md`의 내용을 지침(시스템 프롬프트, 사용자 지침 등)에 붙여 넣어 씁니다.

## 폴더 구조

```text
skills/
  <스킬 이름>/
    SKILL.md        필수. 맨 위 frontmatter에 name, description
    (보조 파일)      선택. 예시, 템플릿 등
```

- 폴더 이름과 frontmatter의 `name`은 같게, 영문 소문자와 하이픈으로 씁니다.
- `description`에는 무엇을 하는 스킬인지와 언제 쓰는지를 씁니다. 에이전트는 이 문장을 보고 스킬을 고릅니다.

## 기여와 유지보수

- 이 저장소는 하이퍼케이프 내부 인원만 수정합니다. **외부 기여(Pull Request, 이슈)는 받지 않습니다.**
- 스킬은 누구나 자유롭게 가져다 쓸 수 있습니다. 고쳐 쓰고 싶으면 fork해서 각자 수정하세요(Apache-2.0).
- 내부 유지보수 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)에 있습니다.

This repository is maintained by Hypercape staff only. We do not accept outside pull requests or issues. You are welcome to use or fork the skills under the Apache-2.0 license.

## 라이선스

[Apache License 2.0](LICENSE)
