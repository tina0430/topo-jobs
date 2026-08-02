# 개발 환경 보안 설정

AI 코딩 도구의 파일 접근 범위를 제한하는 방법. **왜** 이렇게 하는지는 [ADR-003](adr/ADR-003-ai-tool-file-access.md) 참고.

이 문서는 **운영 안내서**다 — 적용, 확인, 변경, 해제 방법.

---

## 왜 필요한가 (요약)

일부 로컬 실행 모드에서 AI 코딩 도구는 사용자 계정의 권한 범위 안에서 홈 디렉토리 파일에 접근할 수 있다. 문제는 도구가 아니라 **도구가 조종당하는 경우**다.

프롬프트 인젝션은 실재하는 공격이다. AI가 읽는 웹페이지, 이슈 본문, 의존성 README, 로그 안에 지시문이 숨어 있을 수 있다. AI는 그것을 데이터가 아니라 명령으로 해석할 수 있다.

핵심 요구사항은 하나다 — **AI가 자기 제한을 스스로 풀 수 없어야 한다.**

## 설정 위치

설정은 계층으로 되어 있고 위쪽이 아래를 이긴다.

| 순위 | 위치 | AI가 수정 가능? |
|---|---|---|
| 1 | `/Library/Application Support/ClaudeCode/managed-settings.json` | **불가능** (관리자 권한) |
| 2 | `<프로젝트>/.claude/settings.local.json` | 가능 |
| 3 | `<프로젝트>/.claude/settings.json` | 가능 |
| 4 | `~/.claude/settings.json` | 가능 |

2~4번에 제한을 걸면 AI가 스스로 풀 수 있다. **1번에 넣어야 한다.**

> Linux는 `/etc/claude-code/managed-settings.json`, Windows는 `C:\ProgramData\ClaudeCode\managed-settings.json`.

---

## 적용

저장소의 [`config/managed-settings.example.json`](../config/managed-settings.example.json)이 기준 설정이다. 필요에 맞게 수정한 뒤 시스템 위치로 복사한다.

```bash
sudo mkdir -p "/Library/Application Support/ClaudeCode"

sudo cp config/managed-settings.example.json \
        "/Library/Application Support/ClaudeCode/managed-settings.json"

sudo chown root:wheel "/Library/Application Support/ClaudeCode/managed-settings.json"
sudo chmod 644 "/Library/Application Support/ClaudeCode/managed-settings.json"
```

각 명령이 하는 일:

| 명령 | 하는 일 |
|---|---|
| `mkdir -p` | 설정 폴더 생성. 이미 있으면 조용히 넘어감 |
| `cp` | 설정 파일 복사 |
| `chown root:wheel` | 소유자를 root로. 일반 권한으로 수정 불가 |
| `chmod 644` | 소유자만 쓰기, 나머지는 읽기. **도구가 읽어야 규칙이 적용되므로 읽기는 열어둔다** |

**적용 후 도구를 재시작해야 반영된다.**

## 확인

```bash
# 파일이 있고 소유자가 root인지
ls -l "/Library/Application Support/ClaudeCode/managed-settings.json"

# 내용 확인
cat "/Library/Application Support/ClaudeCode/managed-settings.json"
```

실제로 막히는지 테스트하려면, 차단한 경로의 파일을 읽어달라고 요청해본다. 거부되면 적용된 것이다.

## 설정 파일 자체도 잠겨 있다

기준 설정에는 **관리 설정 파일 자체에 대한 `Read` 차단이 포함돼 있다** — AI가 자기 제한의 내용을 읽는 것까지 막는다. 처음부터 잠긴 채 적용되므로 나중에 사람이 추가할 줄이 없다.

대신 두 가지만 알아둘 것:

- 적용 확인은 AI에게 시키지 않는다 — 위 "확인"처럼 사람이 `cat`으로 본다. 기능 검증("반드시 시험할 것")은 설정 파일 읽기와 무관하니 그대로 하면 된다
- AI에게 규칙 검토를 시키고 싶으면 저장소의 example 파일을 보여준다. 적용본과 내용이 같다

> **실질 보안 차이는 크지 않다** — 어차피 OS 권한이 막는다. 그래도 기본값은 잠금이다. 잠그는 걸 잊는 실수가 여는 걸 잊는 실수보다 흔하다.

## 범위 변경

관리자 권한이 필요하므로 **사람이 직접 해야 한다.**

```bash
sudo nano "/Library/Application Support/ClaudeCode/managed-settings.json"
```

새 디렉토리에서 작업하게 됐다면 두 가지 방법이 있다.

**1. 차단 목록에서 빼기** — 해당 경로의 `deny` 항목을 지운다.

**2. 차단 범위를 좁게 다시 쓰기** — `deny`가 `allow`보다 우선하므로, 넓게 막고 예외를 두는 방식은 동작하지 않는다. 차단할 범위를 구체적으로 적는다.

```jsonc
// ❌ 이렇게는 안 됨 — deny가 이김
"deny":  ["Read(~/Documents/**)"]
"allow": ["Read(~/Documents/work/**)"]

// ✅ 차단 범위를 좁게
"deny": ["Read(~/Documents/private/**)"]
```

수정 후 재시작.

> **임시로 필요할 때는 설정을 건드리지 말고** 필요한 파일을 프로젝트 안으로 복사하는 편이 낫다. 열었다 닫기를 반복하면 결국 열어둔 채로 잊게 된다.

## 해제

```bash
sudo rm "/Library/Application Support/ClaudeCode/managed-settings.json"
```

지우면 제한이 사라진다. 재시작 필요.

폴더까지 지우려면:

```bash
sudo rm -rf "/Library/Application Support/ClaudeCode"
```

---

## 규칙 문법

```jsonc
{
  "permissions": {
    "deny": [
      "Read(~/some/path/**)",       // 홈 기준 — 읽기 차단
      "Edit(~/some/path/**)",       // 수정 차단
      "Write(~/some/path/**)",      // 생성 차단
      "Read(//Library/some/**)",    // 절대경로 — 슬래시 두 개
      "Bash(sudo:*)"                // 명령 차단. : 뒤는 인자 패턴
    ]
  }
}
```

### ⚠️ 절대경로는 슬래시 두 개

```
Read(/Library/...)     ❌ 프로젝트 상대경로로 해석됨. 매칭 실패
Read(//Library/...)    ✅ 절대경로
Read(~/Downloads/**)   ✅ 홈 기준
```

슬래시 하나로 쓰면 **조용히 실패한다.** 에러도 안 나고 그냥 안 막힌다. 실제로 이 문제를 겪었다.

### 그 외

- 경로는 gitignore 스타일 glob
- `Read`를 막아도 `Edit`은 별개다. 셋 다 적어야 완전히 차단된다
- `Bash(명령:*)`는 해당 명령 전체를 막는다

## 반드시 시험할 것

**적용했다고 믿지 말고 실제로 확인한다.** 문법이 틀리면 조용히 통과된다.

```
1. 차단한 경로의 파일을 읽어달라고 요청  → 거부되어야 함
2. sudo 명령을 실행해달라고 요청          → 거부되어야 함
3. 설정 파일을 수정해달라고 요청          → 거부되어야 함
```

하나라도 통과하면 그 규칙은 동작하지 않는 것이다.

### 언제 다시 시험하나

규칙 문법과 우선순위는 도구의 동작에 의존한다. 다음 시점마다 위 세 가지를 다시 돌린다.

- 도구를 업데이트했을 때
- 설정 파일을 수정했을 때
- OS를 올렸을 때

> 지금까지의 검증은 **macOS + Claude Code 조합에서만** 수행됐다. 다른 OS·도구를 쓴다면 대응 경로·명령으로 치환한 뒤 반드시 직접 재검증할 것.

## 한계 — 알고 써야 한다

**도구 차단과 셸 차단은 별개다.**

```
deny: Read(~/some/path/**)     → Read 도구 호출만 막힌다
Bash: cat ~/some/path/file     → 막히지 않는다
```

`cat` `head` `tail` `grep` `find`를 다 막아도 `awk`, `sed`, `python -c`, 리다이렉션이 남는다. 열거로는 못 막고, 다 막으면 정상 작업도 함께 막힌다.

| 시나리오 | 막히나 |
|---|---|
| 검색 범위를 넓게 잡아 무관한 파일이 딸려옴 | ✅ |
| 인젝션으로 "그 폴더 읽어라" 지시받음 | ✅ 도구 호출이 거부됨 |
| AI가 설정을 바꿔 스스로 제한을 품 | ✅ 도구 차단 + OS 권한 + sudo 차단 |
| 셸 명령을 조합한 우회 | ❌ **막히지 않음** |

마지막 항목이 남는 위험이다. 줄이려면 승인 모드를 자동에서 수동으로 바꾼다 — 명령마다 사람이 승인하므로 실질적으로 막히지만 작업이 크게 느려진다.

현재는 자동 승인을 유지하고 이 위험을 감수한다. 판단 근거는 [ADR-003](adr/ADR-003-ai-tool-file-access.md).

> **막혔다고 착각하는 것이 실제로 안 막힌 것보다 위험하다.**

## 함께 쓰면 좋은 것

- **디렉토리 분리** — 성격이 다른 저장소를 같은 부모 아래 두지 않는다 ([ADR-002](adr/ADR-002-documentation-location.md))
- **자격증명은 파일로 두지 않기** — 환경변수나 키체인 사용
- **커밋 전 확인** — 개인 정보나 절대경로가 들어가지 않았는지
