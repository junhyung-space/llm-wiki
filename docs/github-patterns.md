# GitHub 구현 사례에서 반복적으로 보이는 패턴

> 이 문서는 2026-04-20 기준으로 GitHub의 공개 `llm-wiki` 계열 저장소를 직접 확인하며 정리한 메모다.  
> 목적은 `LLM Wiki` 구현에서 실제로 반복되는 구조가 무엇인지 보고, 현재 `llm-wiki` 문서에 빠진 축이 있는지 점검하는 데 있다.

## 확인한 저장소

- [lucasastorian/llmwiki](https://github.com/lucasastorian/llmwiki)
- [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki)
- [swarmclawai/swarmvault](https://github.com/swarmclawai/swarmvault)
- [kytmanov/obsidian-llm-wiki-local](https://github.com/kytmanov/obsidian-llm-wiki-local)
- [Pratiyush/llm-wiki](https://github.com/Pratiyush/llm-wiki)
- [kenhuangus/llm-wiki](https://github.com/kenhuangus/llm-wiki)

## 직접 확인된 반복 패턴

### 1. `raw`와 `wiki`를 분리하는 기본 구조

여러 구현이 `raw` 또는 그에 준하는 원문 저장층과 `wiki` 또는 파생 문서층을 분리한다.  
예를 들어 `lucasastorian/llmwiki`와 `Astro-Han/karpathy-llm-wiki`는 `raw sources`와 `wiki`를 분명히 나누고, `raw`를 수정하지 않는 원문 층으로 설명한다.

이 패턴은 현재 저장소의 `raw sources / derived wiki / evidence layer` 정의와 잘 맞는다.

### 2. `index`와 `log` 같은 운영 보조 문서

단순 페이지 모음만 두지 않고, `index.md`나 `log.md`를 함께 두는 예가 반복적으로 보인다.  
`Astro-Han/karpathy-llm-wiki`는 `wiki/index.md`와 `wiki/log.md`를 명시하고, `kytmanov/obsidian-llm-wiki-local`도 `index.md`와 `log.md`를 기본 구조에 포함한다.  
`kenhuangus/llm-wiki`는 `wiki/log.md`에 모든 작업을 append-only 형식으로 남긴다고 설명한다.

이 패턴은 위키가 커질수록 `현재 구조를 파악하는 문서`와 `갱신 이력을 추적하는 문서`가 따로 필요해진다는 점을 보여준다.

### 3. frontmatter 중심의 메타데이터와 lifecycle 관리

실제 구현들은 문서 본문만 쓰지 않고, YAML frontmatter로 상태와 신뢰도를 관리하는 경우가 많다.  
`kenhuangus/llm-wiki`는 `status`, `verified`, `last_updated`, `confidence`를 두고,  
`Pratiyush/llm-wiki`는 `draft → reviewed → verified → stale → archived` 같은 lifecycle과 lint 규칙을 강조한다.  
`kytmanov/obsidian-llm-wiki-local`도 frontmatter 기반 운영을 전제로 한다.

이 패턴은 현재 저장소에서 `status`와 `authority`를 따로 두자는 방향과 잘 맞는다.

### 4. lint와 health check를 운영의 일부로 두기

인기 구현들은 거의 예외 없이 위키 점검 단계를 따로 둔다.  
`lucasastorian/llmwiki`는 `Lint`를 핵심 작업으로 두고,  
`Astro-Han/karpathy-llm-wiki`는 broken links, missing index entries, stale cross-references를 점검한다고 설명한다.  
`Pratiyush/llm-wiki`는 구조 점검과 LLM 기반 검증을 포함한 여러 lint 규칙을,  
`kenhuangus/llm-wiki`는 lightweight/deep lint를 분리해 둔다.

즉, 실제 구현에서는 `문서를 쓰는 것`과 `문서를 점검하는 것`이 거의 같은 비중으로 다뤄진다.

### 5. 즉시 반영보다 `draft`나 `candidate`를 거치는 흐름

자동 생성 결과를 곧바로 정식 문서에 반영하지 않고, 중간 검토 단계를 두는 구현도 적지 않다.  
`swarmclawai/swarmvault`는 `compile --approve`와 `wiki/candidates/`를 두고,  
`kytmanov/obsidian-llm-wiki-local`은 `wiki/.drafts/`와 `review`, `approve`, `reject` 흐름을 둔다.

이 패턴은 `자동/반자동` 여부와는 별개로, `정식 반영 전 검토 단계를 둘 것인가`라는 축이 따로 필요하다는 뜻이다.

### 6. 기계가 다시 읽기 쉬운 export 또는 graph 층

일부 구현은 사람이 읽는 위키 외에, 다른 AI나 도구가 다시 읽기 쉬운 export를 함께 만든다.  
`Pratiyush/llm-wiki`는 `llms.txt`, `llms-full.txt`, `graph.jsonld`, per-page `.txt`와 `.json`을 함께 만든다고 밝힌다.  
`swarmclawai/swarmvault`도 markdown 위키뿐 아니라 knowledge graph와 hybrid search를 함께 전면에 둔다.

이 패턴은 `문서 중심형`과 `구조화 데이터 중심형`이 실제 구현에서는 자주 결합된다는 점을 보여준다.

### 7. 질의 결과 자체를 저장해 누적하는 흐름

몇몇 구현은 질문에 대한 답변도 그냥 일회성 출력으로 끝내지 않고, 위키의 일부로 누적한다.  
`lucasastorian/llmwiki`는 좋은 답변이 새 페이지로 다시 저장된다고 설명하고,  
`swarmclawai/swarmvault`는 answers가 기본적으로 `wiki/outputs/`에 저장된다고 말한다.  
`kytmanov/obsidian-llm-wiki-local`도 `query --save`로 질의 결과를 `wiki/queries/`에 남길 수 있다.

이 패턴은 `질문 응답`이 단순 소비형 출력이 아니라, 위키를 더 키우는 입력이 되기도 한다는 점을 보여준다.

## 현재 저장소 문서와의 대조

### 이미 잘 반영된 부분

- `raw sources / derived wiki / evidence layer` 구분
- `status`와 `authority` 중심 메타데이터
- lint 또는 health check의 중요성
- 충돌 표시와 review-needed 계열 처리
- `index`와 `log`의 필요성

### 보강이 필요한 부분

- `정식 반영 전 검토 흐름`을 분류축으로 따로 다루기
- `AI export`나 `graph`를 선택적 구조 요소로 더 분명히 적기
- `질의 결과 저장`을 운영 선택지로 더 분명히 적기

## 현재 프로젝트에 대한 해석

이 저장소는 아직 특정 구현을 그대로 따라가려는 단계는 아니다.  
다만 GitHub 사례를 보면 `LLM Wiki`는 생각보다 자주 아래 두 방향으로 커진다.

- 단순 문서 모음이 아니라 `운영 보조 문서 + 검토 흐름 + 점검 체계`를 갖춘다.
- 사람용 prose만이 아니라 `AI나 도구가 다시 읽기 쉬운 구조화 산출물`도 함께 만든다.

따라서 이 저장소에서는 다음 정도를 기본 원칙으로 두는 편이 자연스럽다.

- 검토가 필요한 프로젝트에서는 `draft` 또는 `candidate` 단계를 허용한다.
- 프로젝트가 이미 `index`, `log`, `queries`, `outputs`, `exports` 같은 보조 구조를 쓰고 있다면 그 구조를 존중한다.
- 문서 중심으로 시작하더라도, 필요하면 graph나 export를 함께 다루는 혼합형으로 확장할 수 있게 본다.

## 메모

이 문서의 목적은 `인기 구현이 이렇다`를 정답처럼 선언하는 것이 아니다.  
반대로, 공개 구현들을 보면 실제 운영에서 무엇이 자주 필요해지는지 미리 볼 수 있다는 점을 남겨두는 데 있다.
