# NUMA 카드 작성 계획 (MIT EECS 관점)

- [x] **원문 확보 및 주제 맵핑**
  - `namu.moe` 미러에서 NUMA 본문을 다운로드하고 `/tmp/numa.txt`로 텍스트를 추출했다.
  - 목차를 NUMA 개요 → Interleaving → 클러스터 비교 → 벤더 지원 순으로 재정렬했다.

- [x] **덱·파일 스코핑**
  - `Operating Systems.md`에 NUMA 카드가 하나뿐임을 확인하고, 같은 파일에 연속된 NUMA 심화 카드를 추가했다.
  - 덱 라인(`TARGET DECK: OperatingSystem.Core`)과 태그를 그대로 유지했다.

- [x] **콘텐츠 추출 플랜**
  - NUMA 정의, Interleaving trade-off, 클러스터 대비 지연, 리눅스/윈도우/구글/오라클/애플 지원 사례를 여섯 개 카드로 작성했다.
  - `/proc/$pid/numa_maps`, Windows 스케줄러, allocator·DB 설정 같은 실무 포인트를 강조했다.

- [x] **MIT 개발자 학부 시각과 시스템 사고 접목**
  - 카드 본문에서 HPC/DB/GC 튜닝, allocator 교체 등 시스템 사고 관점을 포함했다.
  - 기존 스레드 바인딩 카드와 충돌하지 않도록 보완 역할을 하도록 배치했다.

- [x] **빅테크 면접 적합성 검증**
  - Google tcmalloc, Microsoft/Oracle 설정, macOS 미지원 배경 등 실무 질문거리를 포함했다.
  - 추가로 확인할 요구사항은 현재 없다.

- [ ] **작성·동기화 실행**
  - `Operating Systems.md`에 NUMA 카드 6개를 작성했으며 태그/덱 설정을 유지했다.
  - Obsidian → Anki Export Dry-run은 로컬 GUI에서 수동 실행 필요.
