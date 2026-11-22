# Day 5 실습 정리: CLAUDE.md 설계와 PDF 문서 스킬

> 참고 자료: [Day 5 실습 PDF](../네이버클라우드_강의자료/Day-5_실습_CLAUDE.md-설계와-PDF-문서-스킬_v3_marp.pdf) · 원본 60쪽
>
> 일정: 2026. 11. 14(토) 16:00 ~ 17:30 실습 · 17:30 ~ 18:00 정리
>
> 이론은 [Day 5 이론](Day5_이론_정리.md) 참고. 아래 명령은 **강의의 Ubuntu 실습 서버용 절차**다. 현재 Windows 저장소에서 실행한 기록이 아니다.

**오늘의 한 줄 목표**: 같은 요청을 규칙 없이/있게 비교하고, 규칙을 개선한 뒤 PDF를 만들고 다른 형식으로 변환한다.

## 1. 전체 로드맵

| Lab | 내용 | 구분 | 예상 시간 |
| --- | --- | --- | --- |
| 00 | 폴더·주제·전역 규칙·프로그램 준비 | 필수 | 8분 |
| 01 | 프로젝트 규칙 없이 페이지 제작·관찰 | 필수 | 12분 |
| 02 | /init → 규칙 다듬기 → 같은 요청 비교 | 필수 | 15분 |
| 03 | @ 가져오기·조건부 HTML 규칙 | 필수 | 10분 |
| 04 | 교정 저장·개인 메모 | 필수 | 8분 |
| 05 | 문서 스킬 설치·대안 | 필수 | 약 10분 |
| 06 | PDF 생성 후 PNG·Excel·Word·PPT 변환 | PDF + 변환 1종 필수 | 약 20분 |
| 07 | 배포·비교·점검·서버 이미지 | 필수, Git 선택 | 17:30 시작 |

시간은 강의의 대략적인 배분이다. 설치 대기와 확인에 따라 조정한다.

## 2. 시작 전 확인과 기록 카드

- Day 4 서버 운영중, SSH 접속과 `claude --version` 확인.
- Claude Code에서 `/status`로 로그인 상태 확인.
- 주제 하나 선택: 동아리 소개 / 학습 도우미 / 포트폴리오.
- 실명·학번·전화번호 대신 가명·예시 정보 준비.
- `/day5/v0/`와 `/day5/` 비교용 브라우저 탭 준비.

```text
서버 주소: 개인 기록 카드 참조
작업 폴더: /root/day5-lab
주제:
규칙 없는 결과: http://<공인 IP>/day5/v0/
규칙 적용 결과: http://<공인 IP>/day5/
/init 초안 줄 수 / 최종 줄 수:
저장한 교정 규칙:
스킬 설치 방식: 플러그인 / 대안 A / 대안 B
변환 형식: PNG / Excel / Word / PPT
결과 주소: http://<공인 IP>/day5/files/
서버 이미지 확인: yau-web-img-day5 / 확인 시각:
```

비밀번호나 API 키를 이 문서에 채워 커밋하지 않는다.

## 3. Lab 00 — 준비와 프로그램 설치

### STEP 0-1. 폴더 준비

```bash
mkdir -p /root/day5-lab /var/www/html/day5
cd /root/day5-lab
pwd
ls -la
```

| 위치 | 용도 |
| --- | --- |
| /root/day5-lab | 규칙·원본·입력 메모·결과 파일 |
| /var/www/html/day5 | 브라우저에서 확인할 배포 파일 |

**결과 확인**: 현재 경로가 `/root/day5-lab`이다. 기존 `index.html`과 Day 4 작업물은 보존한다.

### STEP 0-2. 전역 규칙 확인

```bash
cat ~/.claude/CLAUDE.md
```

Day 4 규칙이 `/root/day4-lab/CLAUDE.md`에만 있으면 Day 5 폴더에서 자동 적용된다고 가정하지 않는다. 전역 파일이 이미 있으면 덮어쓰지 말고 아래 기준에서 빠진 규칙만 추가한다.

```markdown
# 나의 공통 규칙
- 한국어로 답변한다.
- 명령 실행 전에 목적을 한 줄로 설명한다.
- 기존 웹 파일을 수정하기 전에 백업한다.
- /var/www/html/index_day1.html 수정·삭제 금지.
- 재귀 삭제, SSH·방화벽·계정·비밀번호 변경 금지.
```

새 파일이 필요하면 `mkdir -p ~/.claude` 후 편집기로 작성한다. Claude Code의 `/memory`로 읽힌 위치를 확인한다.

### STEP 0-3. 문서 도구 준비

원본 11~12쪽은 Node.js 22, npm·Python 문서 라이브러리, 변환 도구를 미리 설치하는 절차다. 아래는 강의 명령을 공백과 줄바꿈이 읽히도록 정리한 예시다. **전용 Ubuntu 실습 환경에서 패키지·OS 호환성을 먼저 확인**하고 사용한다.

```bash
cat << 'EOF' > /root/day5-setup.sh
set -e
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y ca-certificates curl git zip unzip python3-pip \
  poppler-utils pandoc qpdf fonts-nanum
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
apt-get install -y nodejs
npm install -g docx pptxgenjs
pip3 install openpyxl pandas reportlab pypdf pdfplumber matplotlib \
  "markitdown[docx,pptx,xlsx]" Pillow defusedxml lxml
if ! grep -q NODE_PATH ~/.bashrc; then
  echo 'export NODE_PATH=$(npm root -g)' >> ~/.bashrc
fi
echo "=== 설치 완료 ==="
EOF
nohup bash /root/day5-setup.sh > /root/day5-setup.log 2>&1 &
tail -3 /root/day5-setup.log
```

원격 설치 스크립트는 내용을 확인한 뒤 실행한다. 설치 중 다른 `apt` 작업을 겹치지 않는다. 시스템 Python이 패키지 설치를 제한하면 강제로 해제하지 말고 가상환경을 사용하며 강사에게 경로 변경을 확인한다.

**예상 결과**: 설치 로그 끝에 완료 문구가 있다. 실패한 경우 로그를 읽고 실패 단계부터 해결한다.

## 4. Lab 01 — 프로젝트 CLAUDE.md 없이 만들기

### STEP 1-1. 메인 페이지

```bash
cd /root/day5-lab
claude
```

Claude Code에 요청:

```text
동아리 소개 사이트의 메인 페이지를 site-v0 폴더에 만들어줘.
```

생성 파일과 색·메뉴·CSS 위치를 기록한다. 이 단계에서도 전역 안전 규칙은 유지한다.

### STEP 1-2. 새 대화에서 두 번째 페이지

```text
/clear
```

```text
site-v0 폴더에 활동 소개 페이지를 하나 더 만들어줘.
```

Claude Code를 종료한 뒤 서버 터미널에서 비교본을 배포한다.

```bash
mkdir -p /var/www/html/day5/v0
cp -r /root/day5-lab/site-v0/. /var/www/html/day5/v0/
ls /var/www/html/day5/v0/
```

**결과 확인**: `http://<공인 IP>/day5/v0/`에서 두 페이지를 볼 수 있다.

| 관찰 | 메인 | 활동 소개 | 차이 |
| --- | --- | --- | --- |
| 색·글꼴 | 기록 | 기록 | 기록 |
| 서로 연결되는 메뉴 | 기록 | 기록 | 기록 |
| 공통 CSS 파일 | 기록 | 기록 | 기록 |
| 파일명·폴더 구조 | 기록 | 기록 | 기록 |
| 모바일 표시 | 기록 | 기록 | 기록 |

차이를 관찰하되 스킬·규칙의 효과를 미리 단정하지 않는다.

## 5. Lab 02 — /init과 규칙 다듬기

### STEP 2-1. 초안 확인

Claude Code에서 `/init`을 실행하고, 생성 전 승인을 확인한다. 서버 터미널에서는 다음으로 내용을 읽는다.

```bash
wc -l /root/day5-lab/CLAUDE.md
cat /root/day5-lab/CLAUDE.md
```

초안에 현재 파일 설명만 있고 앞으로 지킬 기준이 부족한지 확인한다.

### STEP 2-2. 프로젝트 규칙 작성

초안의 필요한 내용은 보존하고 다음 기준으로 편집한다.

```markdown
# Day 5 실습 — 동아리 소개 사이트

## 개요
- 원본: /root/day5-lab/site
- 배포: /var/www/html/day5/
- 순수 HTML·CSS·JS를 사용하고 외부 라이브러리·CDN은 쓰지 않는다.

## 폴더 구조
- 메인: site/index.html
- 나머지 페이지: site/pages/
- 공통 스타일: site/css/style.css

## 디자인 규칙
- 색은 --main, --sub, --bg, --text 변수로 통일한다.
- 모든 페이지에 같은 nav와 footer를 둔다.
- 400px 폭에서도 가로로 잘리거나 메뉴가 겹치지 않게 한다.

## 자주 쓰는 명령
- 배포: cp -r /root/day5-lab/site/. /var/www/html/day5/
- 확인: curl -I http://localhost/day5/

## 작업 규칙
- 새 페이지를 만들면 모든 페이지의 메뉴에 링크를 추가한다.
- 작업 후 배포하고 변경한 파일 목록을 표로 보여준다.
```

AI 점검 요청:

```text
CLAUDE.md에서 꼭 필요한데 빠진 규칙을 3개 이내로 제안해줘.
파일은 고치지 마. /init 초안의 유용한 내용도 놓치지 않았는지 확인해줘.
```

### STEP 2-3. 같은 요청으로 비교

프로젝트 폴더에서 다시 시작하고 `/memory`로 전역·프로젝트 파일을 확인한다.

1. “동아리 소개 사이트의 메인 페이지를 만들어줘.”
2. `/clear` 후 “활동 소개 페이지를 하나 더 만들어줘.”
3. `/day5/v0/`와 `/day5/`를 비교한다.

**결과 확인**: `site/`에 생성되고, 공통 스타일과 메뉴가 적용되며, 배포와 파일 목록 안내까지 수행되는지 확인한다.

## 6. Lab 03 — 규칙 분리와 조건부 HTML 규칙

### STEP 3-1. 디자인 파일로 분리

```text
CLAUDE.md의 디자인 규칙을 docs/design.md로 옮기고,
그 자리에는 @docs/design.md를 남겨줘.
변경할 두 파일의 내용을 먼저 보여줘.
```

승인 후 `/clear`하고 “디자인 규칙 3가지와 읽은 파일을 알려줘”라고 요청한다.

### STEP 3-2. HTML 전용 규칙

`.claude/rules/html.md`를 다음 내용으로 만든다.

```markdown
---
paths:
  - "**/*.html"
---
# HTML 규칙
- head에 viewport meta 태그를 넣는다.
- 메인은 css/style.css, pages/ 안에서는 ../css/style.css를 연결한다.
- 이미지에 alt를 작성한다.
- footer에 © 2026 (가명)을 넣는다.
```

### STEP 3-3. 새 페이지 검사

```text
멤버 소개 페이지를 하나 더 만들어줘.
```

서버 터미널에서 확인:

```bash
grep -n 'footer\|alt=\|style.css' /root/day5-lab/site/pages/*.html
```

**결과 확인**: 새 페이지의 메뉴·상대 CSS 경로·footer·이미지 alt를 실제 HTML과 화면에서 확인한다. 이미지가 없는 페이지는 alt 검사 대상이 없을 수 있다. `/context`로 규칙 사용량도 살펴본다.

## 7. Lab 04 — 교정 저장과 개인 메모

### STEP 4-1. 실제 불편 하나 고치기

```text
모든 페이지에서 현재 페이지의 메뉴를 굵게 표시해줘.
수정 후 확인할 주소를 알려줘.
```

확인 후 추가 요청:

```text
방금 고친 내용을 다음 작업에서도 지킬 수 있게
CLAUDE.md에 넣을 한 줄 규칙을 제안해줘. 문장을 먼저 보여줘.
```

### STEP 4-2. 새 대화로 검증

`/clear` 후 모집 안내 페이지를 요청하고 현재 메뉴 표시가 유지되는지 확인한다.

```bash
cd /root/day5-lab
wc -l CLAUDE.md docs/design.md .claude/rules/html.md
```

### STEP 4-3. 개인용 파일

`CLAUDE.local.md`에 확인 주소·비교 주소·개인 진도를 적고 `.gitignore`에 파일명을 추가한다. 비밀번호·키는 넣지 않는다.

**결과 확인**: 새 세션에서 개인 확인 주소를 읽고, Git 변경 목록에는 개인 파일이 포함되지 않는다. Git 저장소가 준비된 경우 `git check-ignore CLAUDE.local.md`로 제외 여부를 확인한다.

## 8. Lab 05 — 문서 스킬 설치

### STEP 5-0. 도구 설치 확인

```bash
tail -3 /root/day5-setup.log
source ~/.bashrc
node -v
python3 -c "import openpyxl,pandas,reportlab,pypdf,pdfplumber; print('Python OK')"
ls /usr/share/fonts/truetype/nanum/NanumGothic.ttf
```

가상환경을 사용했다면 그 환경의 Python으로 검사한다. 강의 예상값은 Node.js 22 계열, `Python OK`, 글꼴 경로 출력이다.

LibreOffice는 Office 변환·수식 재계산이 필요할 때 선택 설치한다. 기본 설치 작업이 끝난 뒤 수행한다.

```bash
apt-get install -y --no-install-recommends \
  libreoffice-writer libreoffice-calc libreoffice-impress
```

### STEP 5-1. 플러그인 설치

Claude Code 입력창:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/reload-plugins
/skills
```

**결과 확인**: 문서 스킬 4종의 이름과 설명이 보인다. 설치 버전에 없는 명령은 `/help`, `/plugin` 화면으로 확인하고, 적용이 안 되면 재시작한다.

### STEP 5-2. 설치된 설명 읽기

```text
document-skills의 docx·xlsx·pptx·pdf가 언제 쓰이는지
각 description을 한국어 한 줄로 설명해줘.
```

### STEP 5-3. 대안 A·B

| 대안 | 방법 | 확인 |
| --- | --- | --- |
| A | 슬래시 이름 없이 일반 요청으로 라이브러리 사용 | 결과 파일·검사 과정 비교 |
| B | 공개 theme-factory를 개인 스킬 폴더에 설치 | /skills에 이름 확인 |

대안 B의 강의 절차:

```bash
# /root/anthropic-skills가 이미 있으면 다시 clone하지 않고 내용을 확인한다.
git clone --depth 1 https://github.com/anthropics/skills.git /root/anthropic-skills
mkdir -p ~/.claude/skills
cp -r /root/anthropic-skills/skills/theme-factory ~/.claude/skills/
head -4 ~/.claude/skills/theme-factory/SKILL.md
```

강의는 문서 스킬 4종을 임의 폴더 복사하지 않도록 구분한다. 기존 스킬을 덮어쓰지 말고 해당 버전의 라이선스를 확인한다.

## 9. Lab 06 — PDF 생성과 형식 변환

### STEP 6-0. 입력·출력 규칙

```bash
mkdir -p /root/day5-lab/files /root/day5-lab/notes /var/www/html/day5/files
```

CLAUDE.md에 추가할 기준:

- 결과 파일은 `files/`에 저장하고 웹의 `day5/files/`에도 복사한다.
- 다운로드 목록 `files/index.html`을 갱신하고 PNG 미리보기를 넣는다.
- 한글 PDF는 나눔 글꼴을 지정한다.
- 원본을 보존하고 새로운 결과 파일명으로 생성한다.

`notes/club-report.md`에는 강의의 가명 동아리 보고서 예시를 작성한다.

| 월 | 활동 | 참여 인원 | 비고 |
| --- | --- | --- | --- |
| 9월 | 신입 환영회·HTML 기초 | 18 | 신입 7명 |
| 10월 | 클라우드 서버·웹 배포 | 15 | 시험 주간 1회 휴회 |
| 11월 | AI 동아리 사이트 제작 | 16 | 특강 1회 |
| 12월 | 학기 결과 발표 | 20 | 다른 동아리 초청 |

입력에는 개요, 주요 성과, 다음 학기 모집 목표 10명과 6월 프로젝트 발표 계획도 적는다. 해당 정보는 **가상 실습 데이터**이며 본인 동아리의 실제 성과로 제출하지 않는다.

### STEP 6-1. 2쪽 PDF

```text
/document-skills:pdf notes/club-report.md로
files/club-report.pdf를 2쪽으로 만들어줘.
월별 활동은 표로, 주요 성과와 다음 학기 계획은 2쪽에 넣어줘.
```

**확인**: 2쪽, 한글 정상, 월별 데이터 4행. 생성 실패 시 강사가 제공한 예시 PDF를 `files/club-report.pdf`로 받아 이후 변환을 진행한다.

### STEP 6-2. PNG

```text
files/club-report.pdf의 각 페이지를 PNG로 만들고,
1쪽은 가로 300px 썸네일도 만들어줘.
files/index.html에 이미지 미리보기를 추가해줘.
```

**확인**: 페이지 PNG 2장 + 썸네일 1장. 브라우저·폰에서 표시된다.

### STEP 6-3. Excel

```text
files/club-report.pdf의 월별 활동 표를 엑셀로 옮겨줘.
참여 인원 합계·평균 수식과 월별 막대 차트를 넣어줘.
```

**확인**: `18, 15, 16, 20`, 합계 **69**, 평균 **17.25**. 합계·평균은 고정 숫자만 넣은 것이 아니라 수식인지 확인한다. 수식 표시값이 비어 있으면 Excel·LibreOffice에서 재계산한다.

### STEP 6-4. Word

```text
files/club-report.pdf를 읽어 1쪽 Word 요약 보고서를 만들어줘.
요약 3줄, 월별 표, 다음 학기 계획을 넣고
원본에 없는 내용은 (확인 필요)로 표시해줘.
```

**확인**: 1쪽, 요약·표·계획 존재, 숫자 일치. 페이지 수는 실제 문서 프로그램에서 확인한다.

### STEP 6-5. PPT

```text
files/club-report.pdf를 3장 PPT로 만들어줘.
1장 표지, 2장 월별 활동 표 또는 차트, 3장 다음 학기 계획.
site/css/style.css의 색 변수를 사용해줘.
```

**확인**: 3장, 원본 숫자와 색 규칙 일치. theme-factory 적용본은 별도 파일로 비교한다.

### STEP 6-6. 선택 — PDF 편집

워터마크를 넣은 `club-report-mark.pdf`, 첫 PNG를 PDF로 바꿔 붙인 `club-report-all.pdf`를 별도 생성한다. **원본 보존, 워터마크 위치, 합친 파일 3쪽**을 확인한다.

### STEP 6-7. 내려받아 검증

`http://<공인 IP>/day5/files/`에서 파일을 연다. Office가 없으면 예시 파일을 Google Drive에 올려 문서·시트·슬라이드로 확인할 수 있다.

| 확인 항목 | 기록 |
| --- | --- |
| PDF를 만든 스킬과 변환 스킬 | 직접 기록 |
| 자동/직접 호출 여부 | 직접 기록 |
| 원본 숫자·내용 일치 | 직접 확인 |
| 저장·링크·글꼴·색 준수 | 직접 확인 |

## 10. Lab 07 — 배포·비교·Git·백업

### STEP 7-1. 최종 비교

```text
CLAUDE.md의 명령으로 사이트를 배포하고 확인 응답을 보여줘.
```

`/day5/v0/`와 `/day5/`의 메뉴 연결·색·글꼴·모바일 표시를 비교한다. HTTP 200뿐 아니라 실제 페이지도 확인한다.

### STEP 7-2. Git 기록(선택)

Git 저장소를 준비한 뒤 변경을 확인하고 공유할 규칙·문서·소스만 선택해 기록한다.

```bash
git status --short
git diff --check
git check-ignore CLAUDE.local.md
```

`.env`, `.pem`, 개인 메모가 제외되는지 확인한다. 커밋 예시: `docs: Day 5 프로젝트 규칙과 문서 실습 기록`.

### STEP 7-3. 규칙 점검

```text
CLAUDE.md, docs/design.md, .claude/rules/html.md와 전역 규칙에서
모호함·중복·충돌을 표로 보여줘. 고치지는 마.
```

### STEP 7-4. 서버 이미지

1. Claude Code 종료.
2. NCP의 Server 화면에서 대상 서버와 백업 범위 확인.
3. 내 서버 이미지 `yau-web-img-day5` 생성.
4. Server Image 목록에서 생성 완료 확인 후 기록.
5. 기존 백업 정리는 복구에 필요한 이미지가 남는지 확인한 뒤 별도 판단.

Day 6에서 계속 사용할 서버·공인 IP는 이 시점에 반납하지 않는 것이 강의 절차다.

## 11. FAQ

| 증상 | 확인·대응 |
| --- | --- |
| 규칙이 안 읽힘 | 실행 폴더와 /memory, 전역 파일 존재 확인 |
| @ 문서를 모름 | 참조 경로·실제 파일·코드 블록 밖 작성 여부 확인 |
| HTML 규칙 누락 | frontmatter 들여쓰기·paths와 대상 파일 확인 |
| 설치 lock 오류 | 진행 중인 apt 작업 종료를 기다리고 로그 확인 |
| 스킬 설치 거부 | 관리자 제한 확인 후 대안 A·B |
| Cannot find module docx | 작업 환경의 npm 패키지 검색 경로 확인 |
| 한글이 네모로 표시 | 나눔 글꼴 설치·임베딩·렌더 결과 확인 |
| 숫자 불일치 | 추출 표를 원본과 셀 단위로 재비교 |
| files/ 주소 403 | 다운로드 목록 index.html과 권한 확인 |
| 이미지가 목록에 없음 | Server Image의 생성 상태 확인 |

## 12. 완료 체크리스트와 다음 수업

- [ ] 프로젝트 규칙 없이/있게 만든 페이지를 비교했다.
- [ ] 규칙을 분리하고 새 대화에서도 적용되는지 확인했다.
- [ ] 교정 규칙 1개 이상을 기록했다.
- [ ] 문서 스킬 또는 대안을 준비했다.
- [ ] PDF 생성 + 변환 1종 이상을 직접 열어 확인했다.
- [ ] 한글·숫자·링크를 원본과 비교했다.
- [ ] 서버 이미지 생성 상태를 기록했다.

다음은 [Day 6 실습](../Day6/Day6_실습_정리.md)의 좋은 요청·문서 묶음·나만의 스킬이다.

[전체 정리 현황](../README.md) · [Day 5 이론](Day5_이론_정리.md)
