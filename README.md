# AI Skill

오늘의집 PD팀 공용 Claude 스킬 저장소입니다.
[PD AI Workflow Map](https://ohouse-product-design.github.io/AI-Workflow/%5BYH%5DLoadmap/ai-workflow-map.html) — **3. Handoff & QA** 그룹 스킬을 포함하며, 팀 전체 워크플로우를 커버하는 방향으로 지속 확장됩니다.

---

## 스킬 목록

| 스킬명 | 설명 | 트리거 | 담당자&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 상태 |
|---|---|---|---|---|
| **state-verifier** | 디자인 단계 UI 상태 누락 및 엣지케이스 자동 탐지 | `상태 체크해줘` / `엣지케이스 뽑아줘` | Deeer | ✅ 운영 중 |
| **spec-policy-handoff** | Figma 화면 구조 기반 핸드오프 주석 초안 생성 | `주석 써줘` / `spec 달아줘` | Deeer | ✅ 운영 중 |
| **design-review** | 디자인 리뷰 워크플로 (페르소나→VOC→리뷰→스펙→크리틱) | `#페르소나` / `#유저보이스` / `#리뷰` / `#스펙` / `#크리틱` | Deeer | ✅ 운영 중 |
| **user-voice** | 유대시 VOC 조회 및 디자인/기획 근거 활용 | `유저 의견 찾아줘` / `VOC 근거` | Deeer | ✅ 운영 중 |
| **funnel-check** | PD가 화면 데이터를 정확하게 측정 — flow(플로우 전환률) / audit(화면 element 사용도) 두 mode | `전환률 알려줘` / `퍼널 보여줘` / `사용도 분석` / `audit` | Yohan | ✅ v1.2 |
| **log-explore** | 오늘의집 로그 체계 탐색 + page_id 도메인 매핑 가이드 (funnel-check 의존) | `이 화면 로그 뭐 있어` / `page_id 뭐야` / `enum 값 알려줘` | Yohan | ✅ 운영 중 |
| **log-query** | 로그 명세 기반 athena 쿼리 생성/실행 — 표준 패턴 강제(파티션 필수, user_id>0, platform 필터) (funnel-check 의존) | `athena 쿼리 만들어줘` / `로그 데이터 뽑아줘` | Yohan | ✅ 운영 중 |
| **log-spec** | 로그센터 명세 조회 — URL/spec_id/page_id/한글 화면명 모두 입력 가능 (funnel-check 의존) | `로그 명세 보여줘` / `spec 찾아줘` / `constraint_dsl 뭐야` | Yohan | ✅ 운영 중 |
| **jira-qa-bug** | QA/검수 단계 버그(디자인·정책·스펙·콘텐츠)를 Jira 티켓으로 자동 발행 — 프로젝트 매핑·라벨·본문 구조·담당자 lookup·발행 전 컨펌까지 박제. 최초 사용 시 본인 패턴 자동 분석해 디폴트 셋업 | `버그 티켓 만들어` / `QA 버그 등록` / `디자인 리포팅 티켓` | Deeer | ✅ 운영 중 |
| **admin-hub** | 오늘의집 사내 어드민 디자인 자동화 통합 진입점 — 도메인(커머스/광고/물류) 선택 시 sub-skill 위임 + 호스팅 자동화(Vercel/사내 정적 서버) | `/admin-hub` / `어드민 디자인` / `어드민 페이지 만들어줘` | Lana | ✅ 운영 중 |
| **prd-to-prototype** | PRD→스펙독→프로토타입 4단계 워크플로 — PRD 탭 읽기→스펙독 정규화→사용자 확인→Next.js 페이지 구현. admin-prototype 스캐폴드 레포 내에서 동작 | `/prd-to-prototype` / `프로토타입 만들어줘` / `이 PRD로 페이지` | Lana | ✅ 운영 중 |
| **component-description** | 컴포넌트 description(명세서) 자동 작성 — Figma 노드→5섹션(Theme·Context·Anatomy·Guidelines·Behavior). ODS 자동 참조, 피그마 직접 반영(텍스트 교체·항목 추가) | `/cd` / `컴포넌트 설명 써줘` / `description 작성` | Gina | ✅ 운영 중 |
| **lofi-wire** | Lo-fi 와이어프레임 HTML 생성 — 구조 합의·옵션 비교·개념 시각화·핸드오프 전 검토용. 그레이스케일 톤 + 공용 컴포넌트 라이브러리 자동 적용, 마스킹 후 개인 GitHub Pages로 공유 가능 | `와이어 만들어줘` / `lofi` / `구조 보여줘` / `옵션 비교` | Deeer | ✅ 운영 중 |
| **anti-slop** | LifeService UXUI 지식 위키를 LLM Wiki 패턴으로 유지·조회 — ingest(새 소스를 녹임) / query(위키로 답하고 되적재) / lint(모순·stale·고아·드리프트 검진 7종). 위키·원전을 스킬 폴더에 동봉 | `위키에 넣어줘` / `위키 린트 돌려줘` / `위키에서 찾아줘` | Jisun | ✅ 운영 중 |
| **lokalise-key** | 앱 네이티브 문구의 Lokalise 키를 String ID 규칙 문서 기준으로 이름 제안, 확인 후 API로 등록하고 다시 조회해 검증. 피그마 Lokalise Keys 표기까지. 방금 만든 키의 이름 바꾸기, 삭제는 안전 조건 안에서만. 개인 Lokalise API 토큰(키체인) 필요 | `로컬라이즈 키 등록해줘` / `Lokalise 키 만들어줘` | Deeer | 🧪 베타 |

---

## 설치

### Claude Code

`CLAUDE.md`에 스킬 경로를 추가하세요 (`shared/CLAUDE.md.template` 참고).

```markdown
## Skills
- state-verifier: ~/claude-skills/skills/state-verifier/SKILL.md
- spec-policy-handoff: ~/claude-skills/skills/spec-policy-handoff/SKILL.md
- design-review: ~/claude-skills/skills/design-review/SKILL.md
- user-voice: ~/claude-skills/skills/user-voice/SKILL.md
- funnel-check: ~/claude-skills/skills/funnel-check/SKILL.md
- log-explore: ~/claude-skills/skills/log-explore/SKILL.md
- log-query: ~/claude-skills/skills/log-query/SKILL.md
- log-spec: ~/claude-skills/skills/log-spec/SKILL.md
- jira-qa-bug: ~/claude-skills/skills/jira-qa-bug/SKILL.md
- lokalise-key: ~/claude-skills/skills/lokalise-key/SKILL.md
- admin-hub: ~/claude-skills/skills/admin-hub/SKILL.md
- component-description: ~/claude-skills/skills/component-description/SKILL.md
- lofi-wire: ~/claude-skills/skills/lofi-wire/SKILL.md
- anti-slop: ~/claude-skills/skills/anti-slop/SKILL.md
```

> **anti-slop 사용 시:** 위키의 `wiki/references`(44페이지 캐시)와 `wiki/SKILL.md` 는 아직 이 레포에 없는 `lifeservice-uxui` 스킬의 파일입니다. 해당 스킬을 확보한 뒤 심볼릭 링크로 연결해야 위키가 완성됩니다 — 링크 방법은 `skills/anti-slop/SKILL.md` § 설치 참고.

> **funnel-check 사용 시:** `log-explore`, `log-query`, `log-spec` 3개를 같이 등록해야 합니다 (의존 인프라). 메인 README 표 하단의 의존 표시 참고.

### Cursor

1. `.mdc` 파일 빌드

```bash
~/claude-skills/scripts/build-cursor.sh
```

2. 프로젝트에 심볼릭 링크 설정

```bash
~/claude-skills/scripts/setup-cursor.sh /path/to/your/project
```

---

## 스킬 업데이트 받기

```bash
cd ~/claude-skills && git pull origin main
```

---

## 새 스킬 추가하는 법

`skills/{스킬명}/` 폴더를 만들고 SKILL.md와 cursor.yaml을 작성한 뒤 PR을 올려주세요.
기존 스킬 폴더를 참고하면 됩니다.

스킬 수정 후에는 빌드 스크립트를 실행해 Cursor용 `.mdc` 파일을 업데이트하세요.

```bash
~/claude-skills/scripts/build-cursor.sh
```

---

## 문의 및 개선 제안

사용 중 이슈나 아이디어는 [Issues](https://github.com/Ohouse-product-design/AI-Skill/issues)에 남겨주세요.
