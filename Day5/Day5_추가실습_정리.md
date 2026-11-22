# Day 5 추가 실습 정리: 쉬운 SKILL 실습 5가지

> 참고 자료: [쉬운 SKILL 실습 5가지 PDF](../네이버클라우드_강의자료/Day-5_추가실습_쉬운-SKILL-실습-5가지_v1_marp.pdf) · 원본 27쪽
>
> 위치: Day 5 추가 자료 · Ubuntu 서버와 Claude Code 사용 · 약 90분, 생성 아트는 선택
>
> 강의 절차를 정리한 문서이며 실제 실행 결과가 아니다. [본 실습](Day5_실습_정리.md)의 문서 변환과 별도로 진행한다.

**오늘의 한 줄 목표**: 브라우저에서 보이는 결과로 스킬의 효과, 구조, 자동 호출 조건을 이해한다.

## 1. 실습 로드맵

| Lab | 내용 | 목표 | 배분 |
| --- | --- | --- | --- |
| 00 | 폴더·스킬 원본 준비 | SKILL.md의 표지·본문 구분 | 약 10분 |
| 01 | 디자인 스킬 전후 비교 | 같은 요청의 결과 비교 | 약 20분 |
| 02 | 테마 변경 | 내용과 디자인 규칙 구분 | 약 15분 |
| 03 | notice-writer 직접 작성 | 짧은 매뉴얼로 형식 재사용 | 약 20분 |
| 04 | description 실험 | 관련·무관 요청의 호출 관찰 | 약 15분 |
| 05 | 움직이는 포스터 | 템플릿·참고 파일 활용 | 선택 |

## 2. Lab 00 — 준비

### 시작 전 점검

- 서버 SSH·웹 접속, `claude --version`, `/status` 확인.
- 비교 결과를 열 PC·스마트폰 준비.
- 기존 개인 스킬 목록을 기록해 실험 조건을 확인.

```bash
mkdir -p /root/skill-lab /var/www/html/skill
mkdir -p ~/.claude/skills
ls ~/.claude/skills/
```

강의의 스킬 원본 준비 명령:

```bash
# 이미 존재하면 다시 clone하지 말고 원본 위치를 확인한다.
git clone --depth 1 https://github.com/anthropics/skills.git /root/anthropic-skills
ls /root/anthropic-skills/skills/
head -5 /root/anthropic-skills/skills/theme-factory/SKILL.md
```

강의는 `frontend-design`, `theme-factory`, `algorithmic-art`를 공개 스킬 예시로 안내한다. 사용할 버전의 라이선스를 읽고 복사한다. 문서 스킬 4종은 [본 실습의 플러그인 경로](Day5_실습_정리.md)로 구분한다.

```text
~/.claude/skills/스킬이름/
  SKILL.md       # 이름·description·절차
  themes/        # 선택: 참고 자료
  templates/     # 선택: 시작 양식
  scripts/       # 선택: 도구 실행
```

**공통 확인 순서**: 폴더 준비 → Claude Code 재시작 또는 설치 버전의 다시 읽기 명령 → `/skills` → 요청 → 사용 표시와 결과 확인.

## 3. Lab 01 — 스킬 없이/있게 비교

### STEP 1-1. 기준 결과 만들기

`/root/skill-lab`에서 실행하고 요청한다.

```text
동기 MT 안내 페이지를 /var/www/html/skill/mt-a.html에 만들어줘.
- 경주 1박 2일, 11월 29~30일, 8명, 1인 회비 7만 원
- 일정표·준비물·회비 안내·문의(과대표 A)
- HTML·CSS 한 파일
```

강의의 날짜는 실습 예시이며 실제 예약·학과 공지가 아니다. 화면과 생성 과정을 기록한다.

기존에 관련 스킬이 있다면 “스킬 없는 결과”라는 조건이 성립하지 않을 수 있다. 개인 스킬을 삭제하지 말고 적용된 스킬과 실험 조건을 기록한다.

### STEP 1-2. 디자인 스킬 준비

Claude Code 종료 후 서버 터미널:

```bash
cp -r /root/anthropic-skills/skills/frontend-design ~/.claude/skills/
head -5 ~/.claude/skills/frontend-design/SKILL.md
```

동명 스킬이 있으면 먼저 백업·내용 비교를 하고 덮어쓰지 않는다.

### STEP 1-3. 같은 요청 반복

재시작해 `/skills`로 이름을 확인하고, STEP 1-1의 요청에서 출력 파일명만 `mt-b.html`로 바꾼다. 자동 호출 여부를 관찰하고, 직접 호출 실험은 `/frontend-design`을 앞에 붙여 별도로 구분한다.

| 비교 | mt-a | mt-b |
| --- | --- | --- |
| 색·글꼴·정보 구분 | 직접 기록 | 직접 기록 |
| 휴대폰 표시 | 직접 기록 | 직접 기록 |
| 작업 전 질문·계획 | 직접 기록 | 직접 기록 |
| 스킬 사용 표시 | 직접 기록 | 직접 기록 |

**확인**: 두 주소가 열리고 일정·인원·회비가 동일하다. 더 나은 쪽과 이유를 직접 기록한다.

## 4. Lab 02 — 테마만 바꾸기

```bash
cp -r /root/anthropic-skills/skills/theme-factory ~/.claude/skills/
ls ~/.claude/skills/theme-factory/themes/
```

재시작 후 테마 목록과 분위기를 요청한다. 강의 예시는 `ocean-depths`, `golden-hour` 등 10종이며 실제 폴더 목록을 기준으로 고른다.

```text
mt-a.html은 그대로 두고 ocean-depths 테마 적용본을
/var/www/html/skill/mt-theme1.html로 만들어줘.
같은 내용을 golden-hour로 적용한 mt-theme2.html도 만들어줘.
```

**확인**: 원본 보존, 같은 일정·회비·인원, 색·글꼴의 차이. 총회비는 `8 × 70,000 = 560,000원`인지 함께 확인한다.

## 5. Lab 03 — notice-writer 만들기

### STEP 3-1. 파일 작성

`~/.claude/skills/notice-writer/SKILL.md` 예시:

```markdown
---
name: notice-writer
description: 학과·동아리 공지문을 쓸 때 사용. 공지·안내문·알림 요청에 쓴다.
---
# 공지문 작성 규칙
1. 첫 줄은 [공지]와 20자 이내 제목으로 쓴다.
2. 날짜는 YYYY. MM. DD.(요일), 시간은 HH:MM으로 쓴다.
3. 무엇을·언제·어디서·준비물의 4줄 목록을 쓴다.
4. 마지막 줄은 문의: 과대표 A로 쓴다. 실명·전화번호는 넣지 않는다.
5. HTML은 /var/www/html/skill/에 저장한다.
```

강의 예시의 `2026. 11. 20.(목)`은 달력상 금요일이므로 이 정리에서는 날짜·요일 형식을 일반화했다. 예시 날짜를 넣으면 실제 요일까지 확인한다.

### STEP 3-2. 규칙을 다시 말하지 않고 요청

```text
학과 중간 발표 공지를 써줘.
2026년 11월 20일 오후 3시, 공학관 201호, 발표 자료 USB 지참.
```

별도 공지로 “11월 22일 오후 6시 학생회관 3층 동아리 정기 모임”도 요청한다. 첫 공지를 HTML로 만드는 요청을 이어서 한다.

**확인**: `[공지]`, 날짜·시간, 4개 항목, 문의 문구, HTML 저장 위치를 모두 검사한다. 누락된 준비물은 지어내지 않고 확인 필요로 표시한다.

## 6. Lab 04 — description 실험

### STEP 4-1. 구체적 설명으로 테스트

각 요청을 새 대화에서 보내고 사용 표시를 기록한다.

| 요청 | 기대하는 선택 | 관찰 결과 |
| --- | --- | --- |
| 내일 휴강 알림 써줘 | notice-writer 후보 | 직접 기록 |
| MT 회비 안내문 만들어줘 | notice-writer 후보 | 직접 기록 |
| 오늘 점심 메뉴 추천해줘 | 해당 스킬 사용하지 않음 | 직접 기록 |

이는 기대 결과다. 자동 선택을 보장하거나 결과 형식만으로 사용을 확정하지 말고 사용 표시도 확인한다.

### STEP 4-2. 모호한 설명과 비교

1. SKILL.md 원본을 백업한다.
2. `description`만 `도움이 되는 스킬`로 바꾼다.
3. 본문은 유지하고 스킬을 다시 읽힌다.
4. 같은 3개 요청으로 호출 여부를 비교한다.

관찰은 단순 호출 횟수뿐 아니라 **관련 요청에서 호출하고 무관 요청에서는 호출하지 않았는지**로 평가한다.

### STEP 4-3. 직접 호출과 복원

```text
/notice-writer 내일 휴강 알림 써줘.
```

직접 호출 결과를 확인하고 STEP 3-1의 구체적인 설명으로 되돌린다. 설명에는 무엇을 하는지·언제 쓰는지·사용자가 말할 단어를 넣는다.

## 7. Lab 05 — 선택: 움직이는 포스터

```bash
cp -r /root/anthropic-skills/skills/algorithmic-art ~/.claude/skills/
ls ~/.claude/skills/algorithmic-art/templates/
```

재시작 후 요청:

```text
algorithmic-art로 영남대 ○○학과 2026 글자가 들어간
파랑 계열 움직이는 포스터를 /var/www/html/skill/poster.html로 만들어줘.
```

강의 예시는 p5.js를 외부에서 읽는다. [본 실습](Day5_실습_정리.md)의 외부 CDN 금지 규칙과는 **다른 추가 실습 폴더의 예시**다. 적용된 전역 규칙과 충돌한다면 허용 범위를 먼저 정리한다.

**확인**: PC·휴대폰에서 화면 표시, 네트워크 연결, Console 오류, 원본 템플릿 활용. 움직임이 부담스럽다면 정지·동작 줄이기를 요청한다.

## 8. FAQ와 기록 카드

| 증상 | 확인 |
| --- | --- |
| /skills에 없음 | 스킬 폴더 위치·SKILL.md 이름·재시작 |
| 자동 호출 안 됨 | description·직접 호출·사용 표시 |
| 직접 호출도 안 됨 | name·frontmatter의 ---·파일 위치 |
| clone 실패 | 연결 확인 후 강사가 제공한 원본 사용 |
| 404 | /var/www/html/skill/의 실제 파일명 |
| 포스터 빈 화면 | 외부 라이브러리 로딩·Console 오류 |

```text
실습 날짜 / Claude Code 버전:
기존 관련 스킬:
Lab 01 더 나은 결과와 근거:
Lab 02 테마 2종 / 원본 보존 여부:
Lab 03 notice-writer 규칙 검사:
Lab 04 각 요청의 구체적·모호한 설명 비교:
Lab 05 포스터 주소(선택):
```

## 9. 완료 체크리스트

- [ ] Lab 00 폴더·스킬 구조를 확인했다.
- [ ] Lab 01 동일한 요청으로 결과와 사용 조건을 비교했다.
- [ ] Lab 02 내용을 유지한 테마 적용본을 비교했다.
- [ ] Lab 03 직접 만든 스킬의 규칙을 검사했다.
- [ ] Lab 04 설명 실험 후 구체적인 설명을 복원했다.
- [ ] Lab 05 선택 실습 여부를 기록했다.

다음은 [Day 6](../Day6/Day6_이론_정리.md)의 프로젝트 스킬·템플릿·도구 연결이다.

[전체 정리 현황](../README.md) · [Day 5 이론](Day5_이론_정리.md)
