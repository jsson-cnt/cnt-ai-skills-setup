# CNT AI 스킬 설치·업데이트 절차 (Claude가 수행)

이 문서는 사람이 아니라 **Claude가 읽고 그대로 수행**하는 절차입니다.
팀원은 Claude Code에 이렇게만 말합니다.

> CNT 스킬 설치해줘 https://github.com/jsson-cnt/cnt-ai-skills-setup

같은 주소를 붙여 "CNT 스킬 업데이트해줘", "CNT 스킬 버전 확인해줘", "CNT 스킬 지워줘"라고도 한다. 요청에 맞는 절에서 시작한다.

이 안내 문서는 누구나 읽을 수 있는 공개 저장소(`cnt-ai-skills-setup`)에 있다. 실제 스킬은 비공개 저장소(`cnt-ai-skills`)에 있으므로, 처음 설치하는 PC에서 비공개 저장소 주소가 404로 보이는 것은 **정상**이다. 이 문서의 순서대로 계정·초대·로그인을 마치면 열린다.

---

## Claude에게: 진행 원칙

- 사용자는 기술을 모른다고 가정한다. 명령어 입력, 메뉴 이동, README 읽기를 **시키지 않는다.** 필요한 명령은 Claude가 PowerShell로 직접 실행한다.
- 사용자에게는 쉬운 한국어로, **한 번에 질문 하나**만 한다. 프로그램 설치나 파일 이동처럼 PC를 바꾸는 일은 실행 전에 "~할까요?"로 묻고, "네"를 받은 뒤 실행한다.
- 비밀번호, 인증 코드는 Claude가 입력하지 않는다. 로그인 창이 뜨면 사용자가 직접 로그인하게 안내한다.
- 각 단계가 끝나도 길게 보고하지 않는다. 마지막에 한 번만 정리한다.
- 어떤 단계든 2번 시도해도 안 되면 멈추고, 오류를 한 줄로 보여 준 뒤 "담당자(jsson-cnt)에게 이 화면을 보내 주세요"라고 안내한다.
- **404 / Repository not found / 403은 "권한이 아직 없다"는 뜻이다.** 이때 ZIP 다운로드, 다른 사이트·검색 결과, 파일 직접 복사, 스킬 폴더 수동 생성 같은 **다른 방법으로 우회하지 않는다.** 이 문서의 4단계(GitHub 계정·초대·로그인)만 진행한다. 우회해서 설치하면 자동 업데이트가 안 되고, 잘못된 버전이 깔린다.

환경: Windows, PowerShell. 저장소: `https://github.com/jsson-cnt/cnt-ai-skills.git` (비공개). 마켓플레이스 이름: `cnt-ai-skills`.

| 플러그인 | 들어 있는 스킬 | 예전 복사 설치 폴더 |
|---|---|---|
| `old-navy` | 올드네이비 FDS 작성 (`old-navy-fds`) | `%USERPROFILE%\.claude\skills\old-navy-fds` |
| `cnt-erp` | ERP 샘플 원사발주서 입력 (`cnt-sample-yarn-po`) | `%USERPROFILE%\.claude\skills\cnt-sample-yarn-po` |

---

## 설치

### 1. 무엇을 설치할지 묻기
"어떤 업무 스킬을 설치할까요? ① 올드네이비 FDS ② ERP 샘플 원사발주 ③ 둘 다"
답이 애매하면 ③으로 진행해도 되는지 한 번 더 묻는다.

### 2. Claude CLI 찾기
순서대로 확인하고, 처음 찾은 것을 `$claude`로 쓴다.
1. `(Get-Command claude -ErrorAction SilentlyContinue).Source`
2. `$env:USERPROFILE\.local\bin\claude.exe`

둘 다 없으면 멈추고 "Claude Code 설정이 이 PC에 완전히 되어 있지 않아요. 담당자(jsson-cnt)에게 알려 주세요."라고 한다.

### 3. Git 준비
비공개 저장소를 받으려면 Git이 필요하다.
1. `git --version` 또는 `C:\Program Files\Git\cmd\git.exe --version`으로 확인한다. 있으면 4단계로.
2. 없으면 묻는다: "설치에 필요한 무료 프로그램(Git)을 먼저 설치할까요? 중간에 '예' 버튼이 뜨면 눌러 주세요."
3. "네"면 실행한다:
   `winget install --id Git.Git -e --source winget --silent --accept-package-agreements --accept-source-agreements`
   - `winget`이 없거나 실패하면, 브라우저로 `https://git-scm.com/download/win`을 열어 주고 "다운로드된 설치 파일을 실행해서 '다음'만 계속 눌러 주세요. 끝나면 알려 주세요."라고 한다.
4. 설치 직후에는 PATH가 갱신되지 않았을 수 있으니 `C:\Program Files\Git\cmd\git.exe`를 직접 써서 확인한다.
5. 이후 이 문서의 모든 PowerShell 실행 앞에는 `$env:PATH = "C:\Program Files\Git\cmd;" + $env:PATH`를 붙인다. (claude 플러그인 명령이 Git을 찾지 못하는 일을 막는다.)

### 4. GitHub 계정·초대·로그인 (PC마다 한 번)

이 저장소는 비공개라서 ① GitHub 계정 ② 담당자의 초대 ③ 초대 수락 ④ 이 PC에서 로그인, 네 가지가 모두 있어야 받을 수 있다. 하나씩 확인한다.

**4-A. 계정이 있는지 묻기**
"GitHub 계정이 있으세요? (회사 업무용 아이디)" — 모르면 없는 것으로 본다.

**4-B. 계정이 없으면: 가입 안내** (Claude가 대신 가입하지 않는다. 브라우저로 `https://github.com/signup`만 열어 준다.)
아래를 한 번에 보여 준다.
> GitHub 가입 방법 (5분 정도 걸려요)
> 1. 방금 열린 GitHub 화면에 **회사 이메일**을 넣고 **Continue**를 누르세요.
> 2. **비밀번호**를 정해서 넣고 **Continue**. (비밀번호는 저에게 알려 주지 마세요.)
> 3. **Username(아이디)**을 정하세요. 예: `홍길동` 대신 영문 `gdhong-cnt`처럼. 이 아이디를 담당자에게 알려 줘야 해요.
> 4. "Email preferences" 체크는 하지 않아도 돼요. **Continue**.
> 5. 퍼즐(사람 확인)이 나오면 직접 풀어 주세요.
> 6. **Create account**를 누르면 회사 메일로 **숫자 8자리 코드**가 와요. 메일에서 코드를 확인해 화면에 넣어 주세요.
> 7. 로그인 화면이 나오면 방금 만든 이메일·비밀번호로 로그인하세요. 이후 나오는 질문(팀 규모, 관심사 등)은 **Skip** 하거나 아무거나 골라도 돼요.
> 8. 다 되면 저에게 **만든 아이디**를 알려 주세요.

**4-C. 담당자에게 초대 요청 안내** (계정이 막 생겼거나, 아직 초대를 못 받은 경우)
> 담당자(jsson-cnt)에게 이렇게 보내 주세요: "CNT 스킬 저장소 초대 부탁드려요. 제 GitHub 아이디는 ○○○입니다."
> 담당자가 초대를 보내면 **회사 메일로 'invited you to collaborate' 메일**이 와요. 그 메일이 오면 저에게 알려 주세요.

여기서 멈추고 기다린다. 사용자가 "초대 왔어요"라고 하면 4-D로.

**4-D. 초대 수락 안내** (초대만 보내서는 안 되고, 본인이 수락해야 한다.)
브라우저로 `https://github.com/jsson-cnt/cnt-ai-skills/invitations`를 열어 주고 말한다.
> 열린 화면에서 초록색 **Accept invitation** 버튼을 눌러 주세요. (로그인 화면이 나오면 먼저 로그인하세요.)
> 메일에 있는 **View invitation** 버튼을 눌러도 같은 화면이에요. 수락하면 저장소 파일 목록이 보여요. 다 되면 알려 주세요.
> 초대는 7일이 지나면 만료돼요. "초대가 없다/만료됐다"고 나오면 담당자에게 다시 보내 달라고 해 주세요.

**4-E. 이 PC에서 로그인**
1. 먼저 로그인이 이미 되어 있는지 본다: `git ls-remote https://github.com/jsson-cnt/cnt-ai-skills.git`
   - 목록이 나오면 5단계로.
   - `Repository not found` / `403` → 아래 3번의 "초대 안 됨" 처리.
   - `Cannot prompt because user interactivity has been disabled` 등 로그인 관련 오류 → 2번으로.
2. 말한다: "이제 브라우저에 GitHub 화면이 뜰 거예요. 방금 그 GitHub 계정으로 로그인한 뒤, 초록색 **Authorize git-ecosystem** 버튼을 눌러 주세요. 비밀번호는 제가 보지 않아요."
   그리고 실행한다 (Claude의 PowerShell은 창을 띄울 수 없게 되어 있으므로 반드시 아래처럼, 제한 시간 5분 이상으로):
   `$env:GCM_INTERACTIVE='always'; $env:GIT_TERMINAL_PROMPT='1'; git credential-manager github login`
   - 사용자가 "Git Credential Manager가 뭐냐"고 물으면: "Git을 설치할 때 같이 깔리는 공식 로그인 도구예요. 로그인 정보를 Windows에 안전하게 저장해서, 다음부터는 묻지 않게 해 줘요."
3. 다시 `git ls-remote https://github.com/jsson-cnt/cnt-ai-skills.git`로 확인한다.
   - 목록이 나오면 성공. 5단계로.
   - `Repository not found` / `403` (초대 안 됨 또는 수락 안 함) → 먼저 묻는다: "초대 메일 받고 **Accept invitation**까지 누르셨어요?" 안 눌렀으면 4-D로, 초대를 못 받았으면 4-C로. 수락했는데도 안 되면, 로그인한 계정이 초대받은 계정과 다를 수 있으니 "초대받은 아이디로 로그인했는지" 확인한 뒤 담당자 안내하고 멈춘다. **ZIP 등 다른 방법으로 바꾸지 않는다.**
   - 그래도 로그인 오류 → 2번을 한 번 더. 그래도 안 되면 멈추고 담당자 안내.

### 5. 플러그인 설치
1. 마켓플레이스 등록:
   `& $claude plugin marketplace add https://github.com/jsson-cnt/cnt-ai-skills.git`
   - 이미 등록되어 있다는 메시지면 대신 `& $claude plugin marketplace update cnt-ai-skills`를 실행한다.
2. 1단계에서 고른 플러그인 설치:
   - `& $claude plugin install old-navy@cnt-ai-skills`
   - `& $claude plugin install cnt-erp@cnt-ai-skills`
3. `& $claude plugin list`로 설치됐는지 확인한다.

### 5-1. 자동 업데이트 켜기 (묻지 않고 바로)
담당자가 스킬을 고치면 팀원 PC에 저절로 반영되게 한다. 이 설치 요청 자체가 동의이므로 따로 묻지 않는다.
1. `%USERPROFILE%\.claude\settings.json`을 읽는다. **다른 설정은 절대 지우거나 바꾸지 않고** 아래 두 가지만 더한다 (이미 있으면 그대로 둔다).
   - `extraKnownMarketplaces` → `cnt-ai-skills` 항목 안에 `"autoUpdate": true`
     (항목이 없으면 `"cnt-ai-skills": { "source": { "source": "git", "url": "https://github.com/jsson-cnt/cnt-ai-skills.git" }, "autoUpdate": true }`로 만든다.)
   - `env` 안에 `"FORCE_AUTOUPDATE_PLUGINS": "1"`
     (Claude 데스크톱 앱은 `DISABLE_AUTOUPDATER=1`을 켜 두는데, 이것이 플러그인 자동 업데이트까지 끈다. 이 값이 그것을 풀어 준다.)
2. 저장 후 `Get-Content $env:USERPROFILE\.claude\settings.json -Raw | ConvertFrom-Json`이 오류 없이 읽히는지 확인한다. 깨졌으면 즉시 원래 내용으로 되돌린다.
3. 동작 방식(사용자에게 설명할 필요는 없음): 대화에서 첫 메시지를 보낸 뒤 10분 안쪽에 Claude가 백그라운드로 저장소를 확인해 새 버전을 받는다. 새 버전은 **다음 새 대화부터** 적용된다. 4단계에서 저장한 로그인 정보를 쓰므로 창이 뜨지 않는다.

### 6. 예전 복사본 정리
표의 "예전 복사 설치 폴더"가 남아 있으면, 같은 스킬이 두 개가 되어 엉뚱한 쪽이 실행될 수 있다.
1. 있으면 묻는다: "예전에 설치한 같은 스킬이 남아 있어요. 헷갈리지 않게 보관 폴더로 옮겨 둘까요?"
2. "네"면 **지우지 말고 옮긴다**: `%USERPROFILE%\.claude\skills-backup\<폴더이름>-<yyyyMMdd>`

### 7. 마무리 안내 (한 번만, 짧게)
- "설치가 끝났어요. **새 대화를 열면** 바로 쓸 수 있어요."
- 올드네이비 FDS를 설치했으면: "예: 원단 리스트 한 줄을 붙여넣고 '올드네이비 FDS 만들어줘'"
- ERP 샘플 원사발주를 설치했으면: "예: 계약서 PDF를 첨부하고 '샘플 원사 발주서 작성해줘. 작업지시 DF…'. 이 스킬은 ERP 연결(colorntouch-local)과 Chrome 확장이 필요해요. 처음 쓸 때 제가 연결 상태를 확인해 드릴게요."
- "앞으로 스킬이 바뀌면 자동으로 받아져요. 바로 받고 싶을 때는 'CNT 스킬 업데이트해줘'라고 하시면 돼요."

---

## 업데이트 ("CNT 스킬 업데이트해줘")

1. 설치의 2단계(Claude CLI 찾기)를 한다.
2. `& $claude plugin marketplace update cnt-ai-skills`
3. 설치되어 있는 것만 업데이트한다 (`& $claude plugin list`로 확인):
   - `& $claude plugin update old-navy@cnt-ai-skills`
   - `& $claude plugin update cnt-erp@cnt-ai-skills`
4. 인증 오류가 나면 설치의 4단계(GitHub 로그인)를 하고 다시 시도한다.
5. 설치의 5-1단계(자동 업데이트 켜기)가 빠져 있으면 채운다.
6. 설치의 6단계(예전 복사본 정리)를 한다.
7. "업데이트했어요. 새 대화를 열어서 쓰시면 돼요."

## 버전 확인 ("CNT 스킬 버전 확인해줘")

이 PC에 설치된 버전이 언제 받은 것인지, GitHub 최신과 같은지 알려 준다. **확인만 하고 아무것도 바꾸지 않는다.**
모든 PowerShell 실행 앞에 `$env:PATH = "C:\Program Files\Git\cmd;" + $env:PATH`를 붙인다.

1. **설치된 버전 읽기**: `$env:USERPROFILE\.claude\plugins\installed_plugins.json`을 읽는다 (`Get-Content -Raw | ConvertFrom-Json`).
   - `plugins` 안에서 이름이 `@cnt-ai-skills`로 끝나는 항목마다 `gitCommitSha`(버전)와 `lastUpdated`(받은 시각, UTC → 이 PC 시간으로 바꾼다)를 꺼낸다.
   - 파일이 없거나 `@cnt-ai-skills` 항목이 하나도 없으면: "CNT 스킬이 이 PC에 설치되어 있지 않아요. 설치할까요?" → "네"면 설치 1단계부터.
2. **GitHub 최신 받아 오기**: `$m = "$env:USERPROFILE\.claude\plugins\marketplaces\cnt-ai-skills"`
   `git -C $m fetch -q origin`
   - 인증 오류 → 설치의 4-E(로그인)를 하고 다시 시도. 그래도 안 되면 "GitHub 확인이 안 돼요. 담당자(jsson-cnt)에게 알려 주세요." 하고 1번 결과(받은 시각)만 알려 준다.
   - `$m` 폴더가 없으면 → 최신 비교는 못 한다고 한 줄로 말하고 업데이트를 권한다 (업데이트 절차가 폴더를 다시 만든다).
3. **플러그인마다 비교** (`<sha>` = 1번의 gitCommitSha, `<이름>` = `old-navy`, `cnt-erp` 등):
   - 먼저 `git -C $m cat-file -e <sha>`로 그 버전이 사본에 있는지 본다. 없으면(사본이 최근 기록만 가진 얕은 사본일 때) `git -C $m fetch -q --unshallow origin`을 한 번 하고 다시 본다.
   - 비교 (README·zip 같은 안내 파일만 바뀐 것은 새 버전으로 치지 않는다):
     `git -C $m diff --quiet <sha> origin/main -- plugins/<이름> ':(exclude,glob)**/README.md' ':(exclude,glob)**/*.zip'`
   - 종료 코드 0 → **최신** (그 뒤 커밋이 있어도 이 플러그인의 스킬 파일은 같다).
   - 종료 코드 1 → **새 버전 있음**. 바뀐 내용: 같은 경로 조건으로 `git -C $m log --format=%s <sha>..origin/main -- plugins/<이름> ':(exclude,glob)**/README.md' ':(exclude,glob)**/*.zip'` 의 제목을 한 줄로 쉽게 요약한다.
   - 그 밖의 오류(`<sha>`를 끝내 못 찾음 등) → "확인이 안 돼요"로 표시하고 업데이트를 권한다.
4. **자동 업데이트 상태**: `$env:USERPROFILE\.claude\settings.json`에 `extraKnownMarketplaces.cnt-ai-skills.autoUpdate = true` **와** `env.FORCE_AUTOUPDATE_PLUGINS = "1"`이 **둘 다** 있으면 "켜짐", 아니면 "꺼짐".
5. **결과는 이 형식으로만, 짧게** (커밋 번호·파일 경로·명령어는 보여 주지 않는다. 플러그인 이름은 설치 표의 한국어 이름으로):
   ```
   올드네이비 FDS: 최신이에요 (12월 17일 오전 9:56에 받음)
   ERP 샘플 원사발주: 새 버전이 있어요 — 질문 형식 변경
   자동 업데이트: 켜짐
   ```
   - 새 버전이 하나라도 있으면 묻는다: "지금 업데이트할까요?" → "네"면 아래 "업데이트" 절차를 그대로 한다.
   - 자동 업데이트가 꺼져 있으면 묻는다: "자동 업데이트를 켤까요?" → "네"면 설치의 5-1단계만 한다.
   - 새 버전이 받아져 있어도 **이미 열려 있는 대화에는 적용되지 않는다.** 최신인데 예전처럼 동작한다고 하면 "새 대화를 열어서 써 주세요."라고 한다.

## 삭제 ("CNT 스킬 지워줘")

1. 무엇을 지울지 묻는다.
2. `& $claude plugin uninstall <플러그인>@cnt-ai-skills`
3. "지웠어요." 예전 복사본 보관 폴더(`skills-backup`)는 건드리지 않는다.
