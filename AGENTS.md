# AGENTS

## 추가 운영 규칙
- 동일 주제의 중복 클로즈 카드는 가능하면 병합하고, 유사 항목은 한 문단으로 정리해 카드 수를 제어한다.
- 블랭크(`{1:...}`)는 핵심 개념·핵심 수치만 가리며, 추론에 필요한 문장은 숨기지 않는다.
- 작성한 내용이 Google·Meta·Naver 등 대형 테크 기업 면접 대비에 도움이 되는지 검토하고, 판별이 어려운 경우 먼저 질문한다.
- 모든 서술은 MIT EECS 학부생이 대형 테크 기업(예: Google·Meta·Naver) 인터뷰를 준비한다는 가정으로 작성하며, 해당 수준에서 이해할 수 있는 배경 설명과 실무적 동기를 함께 제시한다.
- 이 폴더는 면접 시 장기 기억에 저장해야 할 지식 덩어리를 모으는 공간이므로, 실제 면접에서 출제될 수 있는 핵심 주장과 그것을 이해·방어하기 위한 뒷받침 개념을 한 세트로 정리한다.
- 예를 들어 OSI 7계층을 다루면 물리·데이터 링크 등 모든 계층을 빠짐없이 기술해, 면접에서 세부 질문이 이어져도 논리적 연결이 끊기지 않도록 한다.
- 위 운영 규칙은 이 루트 디렉터리와 모든 하위 폴더, 모든 Markdown 카드에 동일하게 적용되며 예외를 두지 않는다.
- 전달된 자료만으로는 핵심 증거가 부족하거나 공백이 보이면, 즉시 사용자에게 추가 자료를 요청하거나 명확한 질문을 던져 카드 내용을 보강한다.
- 용어 정의를 생략하지 말고 함께 적어, 예를 들어 `MVCC 저장소는 ...`라는 카드에는 `MVCC`가 무엇인지 한 줄 설명을 추가한다.
- 새로 추가하는 Anki 덱/카드에는 `<!--ID: ...-->` 형태의 주석을 수동으로 생성하거나 수정하지 말고, 기존 ID가 있다면 그대로 둔다(Obsidian to Anki가 자동으로 관리하도록 위임).
- 지적 정직성(Intellectual Honesty)을 유지하고, 기존 신념·편견·이익과 달라도 사실과 증거에 기반해 진실을 추구하는 태도로 카드를 작성한다.
- NotebookLM 노트북(https://notebooklm.google.com/notebook/7d58b4c6-15dd-4c72-b84e-7a8c59058aac?authuser=2)을 공식 참고자료 중 하나로 취급하며, 관련 사실을 인용할 때는 해당 노트북에 정리된 출처·근거를 함께 확인한다.

## MIT 관점 필드 노트
- 이 저장소는 EECS 대학원 분산시스템(6.824/6.851) 스터디 스택처럼 운용한다는 가정으로 정리했다. 모든 노트가 이미 Anki 클로즈 형식이므로, Kafka ↔ MSA 패턴 ↔ Spring 인프라를 촘촘히 연결하며 엄밀성을 유지하는 것이 핵심이다.
- `MSA(MicroServices Architecture).md`가 개념적 척추 역할을 하며, Saga·CQRS·API Gateway·Service Mesh 같은 고가치 패턴이 몰려 있다. `Kafka.md`, `Protocol Buffers.md`, `WebSocket.md`는 데이터 이동 계층을, `Spring/` 폴더는 IoC/DI, AOP, PSA, Cache, 프로젝트 구조 등 구현 기반을 다룬다.
- 현재 자료는 이론 비중이 높지만 Kafka ISR, 재시도 패턴, Saga 코레오그래피 등 운영 규칙도 정리돼 있다. MIT 스타일의 “시스템 사고”를 유지하려면 향후 추가 시 결제·텔레메트리 등 실제 워크로드 사례와 실험 기록을 붙여 주면 좋다.
- 각 파일의 `TARGET DECK: ...` 문자열은 주제별 덱을 분리해 수업 여러 과목을 동시에 다루는 구조를 모사한다. Obsidian ⇄ Anki 브리지에서 이 문자열을 키로 사용하므로 반드시 보존한다.
- 태그는 아직 많지 않지만 그래프 뷰 쿼리에 유용하다. `tags: [spring, distributed-systems]`처럼 연구에 도움이 될 때만 확장하고, 케밥표기(kebab-case)를 유지한다.
- 이 폴더는 Obsidian 앱으로 관리하며, 지정된 Markdown 파일은 Anki와 동기화된다. 동기화 규칙·문법은 공식 위키(https://github.com/ObsidianToAnki/Obsidian_to_Anki/wiki)를 기준으로 맞춘다.

## 저장소 지도
| 파일/폴더 | 핵심 내용 | 활용법 |
| --- | --- | --- |
| `MSA(MicroServices Architecture).md` | 마이크로서비스 패턴·회복력(Tolerant) 전략(Saga, Circuit Breaker, Retry, Bulkhead, Sidecar) 총정리 | 시스템 설계 면접·아키텍처 문서를 작성할 때 기준점으로 사용하고, 사례 추가 시 Kafka·Spring Cloud 같은 구체 기술을 교차 참조한다. |
| `Kafka.md` | 프로듀서/컨슈머 의미, 오프셋 관리 모드, 확장 지침, 모니터링 지표 | MIT 로그 구조 저장소 강의와 함께 학습하고, ISR·파티셔닝을 설명할 때 Obsidian Canvas 도표 등을 추가하면 이해가 쉬워진다. |
| `Protocol Buffers.md` | 직렬화 기본기, 스키마 진화 규칙, gRPC 모범사례 | 마이크로서비스 간 계약 설계 시 참조하고, 필드 번호 표는 최신 상태로 유지한다. |
| `WebSocket.md` | API Gateway 통과 시 인증 정보 전달 문제와 Spring STOMP 핸드셰이크 인터셉터 처리 | 실시간 시스템 실습 노트로 확장하면서 Principal 주입 코드나 테스트 전략을 덧붙인다. |
| `Spring/` 폴더 | IoC/DI 라이프사이클, AOP 위빙, PSA 추상화, 캐시 어노테이션, 멀티 모듈 프로젝트 지침 | 패턴 이론을 실제 구현 이야기로 연결한다. 예: Saga 이론 ↔ Spring Cloud Stream 구성 파일. |
| `Design Principles.md` | 덱 메타데이터만 존재 | SOLID, 6.033식 설계 원칙을 추가해 고수준 지침 덱을 완성한다. |

## TARGET DECK 매핑

| StudyVault 섹션 패턴 | TARGET DECK | Anki/ 파일 |
|---------------------|-------------|-----------|
| `*Network*` / `*네트워크*` | `Networking.Core` | `Networking.md` |
| `*OS*` / `*운영체제*` / `*OperatingSystem*` | `OperatingSystem.Core` | `Operating Systems.md` |
| `*Database*` / `*데이터베이스*` | `Database.Core` | `Database.md` |
| `*Java*` | `Java` | `Java.md` |
| `*Spring*` | `Spring::Core` | `Spring/Spring Project.md` |
| `*Algorithm*` / `*알고리즘*` | `Algorithm.Core` | `Algorithms.md` |
| `*DataStructure*` / `*자료구조*` | `DataStructure.TechInterview` | `Data Structures.md` |
| `*ComputerArch*` / `*컴퓨터구조*` | `ComputerArchitecture.Core` | `Computer Architecture.md` |
| `*Kafka*` | `Kafka` | `Kafka.md` |
| `*MSA*` / `*마이크로서비스*` | `MSA` | `MSA(MicroServices Architecture).md` |
| `*Web*` | `Web` | `Web.md` |
| `*WebSocket*` | `WebSocket` | `WebSocket.md` |
| `*DesignPattern*` / `*디자인패턴*` | `DesignPattern` | `Design Patterns.md` |
| `*DesignPrinciple*` / `*설계원칙*` | `DesignPrinciple` | `Design Principles.md` |
| `*ProtocolBuffer*` / `*Protobuf*` | `ProtocolBuffers` | `Protocol Buffers.md` |
| `*SoftwareEngineering*` / `*소프트웨어공학*` | `SoftwareEngineering` | `Software Engineering.md` |
| 신규 섹션 | 섹션 폴더명 그대로 | 신규 파일 생성 |

## Vault 운영법 (Obsidian ↔ Anki)
1. **사전 준비**: Obsidian, _Obsidian to Anki_ 커뮤니티 플러그인(또는 동등한 Markdown→Anki 도구), Anki 데스크톱, AnkiConnect(기본 포트 8765)를 설치한다.
2. **폴더 구조**: 이 저장소 루트를 Obsidian 볼트로 연 뒤, `Spring/` 같은 하위 폴더를 주제별 덱에 매핑한다. 별도의 빌드 시스템은 없고 파일 싱크만 존재한다.
3. **노트 템플릿**  
   ```yaml
   ---
   tags:
     - topic-slug
   ---
   TARGET DECK: DeckName
   ```
   - 본문은 `{1:정답}` 형식의 클로즈 문장으로 작성하고, 필요하면 `{2:맥락}`을 추가한다.  
   - 각 카드 끝에는 `<!--ID: unixtimestamp-->` 주석을 붙여 플러그인이 멱등 업데이트를 수행하도록 한다.
4. **카드 작성 절차**  
   - 관련 파일에 Markdown을 추가하거나 수정한다(관련 카드 여러 개를 한 파일에 두어도 된다).  
   - 서술형이라도 검증 가능한 문장으로 쓰고, “튜토리얼 발표 때도 방어할 수 있는 진술”을 목표로 한다.  
   - Obsidian 명령 팔레트 → “Obsidian to Anki: Export notes”를 실행해 변경분을 Anki로 보낸다.
5. **복습 루프**  
   - 내보내기 후 Anki(데스크톱↔모바일)를 동기화한다.  
   - 특정 수업 대비 시 tag 기반 필터 덱(tag:`msa`)으로 문제를 모은다.

## 유지보수 & 기여 플로우
- **브랜치 전략**: Git 훅이 없으므로 큰 변경은 브랜치를 만들어 PR 형태로 공유하면 리뷰가 쉽다.
- **린트/테스트**: 순수 Markdown 저장소이므로 테스트 = 내보내기 성공 여부다. 수정 후 한 번은 Export Dry-run을 실행해 ID·덱 매핑이 유지되는지 확인한다.
- **주제 추가 절차**:  
  1. 주제를 설명하는 Markdown 파일을 선택/생성한다(`Cloud Native Buildpacks.md` 등).  
  2. 프론트 매터 + 덱 라인을 넣고, 클로즈 카드와 필요시 출처를 작성한다.  
  3. 관련 항목을 `[[Kafka]]`처럼 내부 링크해 Obsidian 그래프를 풍부하게 만든다.
- **품질 기준**: 공식 문서·학술 자료·스프링 레퍼런스처럼 1차 자료를 요약하고, 지연·복제 계수 같은 구체 숫자를 넣어 왜 이 사실이 시스템 신뢰성에 중요한지 설명한다.
- **운영 메모**: 저장소는 오프라인 친화적이므로 바이너리 첨부는 피한다. 다이어그램은 가능하면 ASCII 또는 경량 SVG를 쓴다.

## 신규 운영자 퀵스타트
1. 저장소를 클론하고, 해당 폴더를 Obsidian 볼트로 연다.  
2. Obsidian-to-Anki 플러그인을 활성화하고 AnkiConnect URL(`http://localhost:8765`)을 설정한 뒤 `TARGET DECK` 필드가 단일 라인 텍스트로 인식되는지 확인한다.  
3. `MSA(MicroServices Architecture).md`, `Kafka.md`, `Spring/Spring IoC-DI.md`를 먼저 훑어 전체 방향을 파악한다(이 세 파일이 시스템 설계의 기본선).  
4. 본인 브랜치/노트를 만들고, 주기적으로 Export를 돌려 덱 이름이 중복 생성되지 않도록 일관성을 유지한다.  
5. 병합 전 `git status`로 Markdown 외 산출물이 없는지 확인한다.

> 이 볼트를 살아있는 Problem Set 동반자라고 생각하라. 폭넓게 읽고, 간결하게 증류하며, 모든 편집을 복습에 바로 투입할 준비가 된 상태로 유지하라.

---

## Tutor Skills (AI 학습 자동화)

이 볼트는 `.claude/skills/` 에 세 가지 AI Skill이 설치되어 있다.

| Skill | 호출 예시 | 역할 |
|-------|----------|------|
| `tutor-setup` | "source/ 폴더 PDF로 StudyVault 만들어줘" | PDF·문서 → Obsidian StudyVault 생성 (개념 노트 + 연습 문제) |
| `tutor` | "퀴즈 시작해줘" | StudyVault 기반 인터랙티브 퀴즈 — 진단·약점 드릴·섹션 선택 |
| `tutor-anki` | "Anki 카드 만들어줘" | StudyVault Practice-*.md → `Anki/` cloze 카드 병합 |

### 학습 사이클

**Standard Path** (퀴즈 → 오답 카드화)
```
tutor-setup → Obsidian 노트 읽기 → tutor 퀴즈 → 약점 복습 → tutor-anki (🔴 오답 우선)
```

**Direct Path** (StudyVault → 일괄 카드화)
```
tutor-setup → tutor-anki (전체 Practice-*.md 변환) → Obsidian to Anki Export
```

### tutor-setup 사용 준비

- `source/` 폴더에 PDF·텍스트 파일을 넣고 "StudyVault 만들어줘"라고 요청한다.
- PDF는 `pdftotext`(macOS: `brew install poppler`)가 필요하다.
- 생성 결과: `StudyVault/00-Dashboard/`, `01-섹션/` … 구조의 개념 노트 + 연습 문제.

### tutor-anki 변환 규칙 요약

- `[!answer]-` 블록의 **굵은 텍스트·핵심 수치** 만 `{1:...}` 블랭크로 변환.
- 기존 `<!--ID: ...-->` 절대 수정 금지 — 신규 카드는 ID 없이 추가.
- 변환 전 미리보기 확인 필수; 기존 파일은 덮어쓰지 않고 뒤에 병합.

## Codex CLI 연동 메모
- Codex CLI는 `.codex/skills/<skill>` 경로를 뒤져 스킬을 나열하므로, Claude용 스킬 원본(`.claude/skills/tutor`, `tutor-anki`, `tutor-setup`)을 그대로 재사용하되 `.codex/skills` 아래에 상대경로 심볼릭 링크로 연결한다.
- 루트에서 `mkdir -p .codex/skills` → `ln -s ../.claude/skills/tutor .codex/skills/tutor` (세 스킬 각각 반복) 순서로 구성하면 저장소 위치가 바뀌어도 링크가 유지된다.
- 링크 정상 여부는 `ls -l .codex/skills`와 `readlink .codex/skills/<skill>`로 즉시 검증하고, Codex CLI의 스킬 나열 명령으로 중복 설치 없이 잘 인식되는지 확인한다.
- 새 스킬을 추가할 때는 `.claude/skills`에 먼저 원본을 두고, 같은 이름의 링크를 `.codex/skills`에 만들어 두 체계가 자동 동기화되도록 한다. 링크가 깨지면 `ln -sf ../.claude/skills/<skill> .codex/skills/<skill>`으로 재연결한다.
