# llm-wiki

`llm-wiki`는 프로젝트에 맞는 `LLM Wiki` 프롬프트와 운영 기준을 정리하는 저장소다.  
목표는 어떤 프로젝트든 그 프로젝트의 문서와 맥락에 맞는 위키 구조를 만들고, 프로젝트가 진행되면서 새 정보가 쌓일 때마다 그 구조와 문서를 계속 갱신할 수 있게 프롬프트를 다듬는 것이다.

이 저장소에서 정의와 분류를 먼저 다루는 이유는, 프롬프트를 바로 쓰기보다 `LLM Wiki`를 어떤 구조로 이해할지 기준을 먼저 세워야 하기 때문이다.  
즉, 정의와 분류는 끝이 아니라 프롬프트 설계를 위한 바탕에 가깝다.

## 이 저장소에서 다루는 것

- `LLM Wiki`를 어떤 구조로 볼 것인지에 대한 작업 정의
- `LLM Wiki`의 구조와 분류 기준
- 프로젝트별 위키 구조를 만들기 위한 프롬프트 방향
- 언제 합성하고 무엇을 최종 기준으로 둘지에 대한 운영 기준
- 생성된 위키를 어떻게 갱신하고 유지할지에 대한 기준
- 문제가 되기 쉬운 지점과 논쟁 포인트
- 실제 사용을 위한 공통 프롬프트 초안
- `LLM`이 한 번에 참고할 수 있는 단일 기준 문서
- 실제 붙여넣어 사용할 수 있는 공통 코어 프롬프트
- 공통 코어 프롬프트를 시험해볼 수 있는 예시 입력과 체크리스트
- 공통 코어 프롬프트가 내야 하는 기대 출력 예시
- 공통 코어 프롬프트를 실제 모델에 넣어 평가하는 실전 테스트 절차

## 현재 확정한 필수 원칙

지금 단계에서 먼저 고정하는 코어는 아래 다섯 가지다.

1. `raw sources`와 `derived wiki`를 분리한다.
2. `raw sources`를 최종 기준으로 두고, `derived wiki`는 기본적으로 파생 문서로 본다.
3. 최소 메타데이터로 `status`, `authority`, `updated_at`, `last_verified_at`를 사용한다.
4. 충돌과 불확실성은 숨기지 않고 `review_needed`나 `확인 필요 항목`으로 드러낸다.
5. 수정이나 제안에 앞서 항상 입력 자료와 기존 위키를 크로스 체크한다.

이 다섯 가지는 현재 저장소에서 선택 항목보다 먼저 지켜야 하는 최소 코어다.

## 퀵 사용 방법

가장 빠르게 쓰려면 아래 순서로 진행하면 된다.

1. `LLM`에게 [단일 기준 문서](prompts/compiled-reference.md)와 [공통 코어 프롬프트](prompts/core-v1.md)를 기준으로 보라고 전달한다.
2. 프로젝트의 `raw sources`와 기존 `derived wiki` 문서를 함께 넣는다.
3. 새 위키를 만들지, 기존 위키를 갱신할지 요청한다.

저장소 URL을 함께 전달해야 할 때는 아래 주소를 기준으로 참고하라고 말하면 된다.

- 저장소 URL: [https://github.com/junhyung-space/llm-wiki](https://github.com/junhyung-space/llm-wiki)

### 가장 짧은 요청

```text
compiled-reference와 core-v1를 기준으로 이 프로젝트용 위키를 만들어줘.
```

### 기본 요청

```text
compiled-reference와 core-v1를 기준으로 이 프로젝트에 맞는 LLM Wiki를 만들어줘.
raw sources와 derived wiki를 구분하고, 기존 문서와 새 자료를 크로스 체크해서 필요한 문서 구조와 갱신안을 제안해줘.
```

### 저장소 URL과 함께 요청

```text
https://github.com/junhyung-space/llm-wiki 저장소를 참고해줘.
특히 prompts/compiled-reference.md와 prompts/core-v1.md를 기준으로 이 프로젝트에 맞는 LLM Wiki를 만들어줘.
raw sources와 derived wiki를 구분하고, 기존 문서와 새 자료를 크로스 체크해서 필요한 문서 구조와 갱신안을 제안해줘.
```

### 기존 위키 갱신 요청

```text
compiled-reference와 core-v1를 기준으로 현재 위키를 갱신해줘.
raw sources를 최종 기준으로 두고, derived wiki는 파생 문서로 처리해줘.
충돌이나 미확정 사항은 review_needed 또는 확인 필요 항목으로 드러내줘.
```

### 모델 테스트용 요청

```text
core-v1와 example-input-scenario를 기준으로 위키 갱신 제안을 해줘.
expected-output-example과 validation-checklist로 비교할 수 있게 작성해줘.
```

### 권장 입력 묶음

- `raw source` 1개 이상
- 기존 `derived wiki` 1개 이상
- 더 최신인 `raw source` 1개
- 아직 확정되지 않은 정보 1개

가능하면 첫 실행에서는 추가 힌트를 많이 붙이지 말고, 첫 응답을 그대로 본 뒤에 조정하는 편이 좋다.

## 읽는 순서

1. [정의](docs/definitions.md)
2. [분류](docs/classification.md)
3. [리스크와 논쟁](docs/risks-and-debates.md)
4. [GitHub 구현 패턴 메모](docs/github-patterns.md)
5. [LLM Wiki 단일 기준 문서](prompts/compiled-reference.md)
6. [공통 프롬프트 초안](prompts/base-draft.md)
7. [공통 코어 프롬프트 v1.0](prompts/core-v1.md)
8. [검증용 예시 입력](prompts/example-input-scenario.md)
9. [기대 출력 예시](prompts/expected-output-example.md)
10. [검증 체크리스트](prompts/validation-checklist.md)
11. [실전 테스트 절차](prompts/practical-test-procedure.md)

## 문서 작성 원칙

- 문서는 한국어를 기본으로 작성한다.
- 전문 용어는 필요하면 그대로 사용하되, 처음 나올 때 짧게 풀어쓴다.
- 설명은 가능하면 `무엇인가`, `왜 필요한가`, `어떻게 나눌 수 있는가`, `어디서 문제가 생기는가`의 순서로 전개한다.
- 수정이나 제안에 앞서 먼저 근거 자료를 확인하고, 현재 문서와 크로스 체크한다.
- `원문에서 직접 말한 것`, `원문으로부터 추론한 것`, `프로젝트 운영을 위해 추가한 판단`을 가능하면 구분해서 적는다.
- 근거가 약하거나 아직 확인하지 못한 내용은 확정적으로 쓰지 않는다.
- 정의와 분류를 먼저 세우고, 프롬프트는 그 뒤에 초안 형태로 연결한다.
- 프롬프트 초안은 바로 확정하지 않고, 실제 사용 목적과 함께 다시 논의한다.

## 현재 단계

현재는 특정 AI에 종속되지 않는 `LLM Wiki` 공통 프롬프트 초안을 만드는 데 집중한다.  
이 프롬프트는 특정 하나의 프로젝트에만 묶이지 않고, 어떤 프로젝트에도 맞게 위키 구조를 설계하고 문서를 계속 갱신할 수 있는 방향을 목표로 한다.

또한 `지속적으로 위키 문서를 써두는 방식`과 `필요할 때 원문을 다시 읽고 합성하는 방식`의 차이도 함께 검토한다.

이후에는 필요하면 이 공통 프롬프트를 바탕으로 모델별 보정 버전을 따로 만들 수 있다.

다만 정의와 분류 문서는 내가 개념을 분명하게 이해하기 위한 개인 학습 관점에서 먼저 정리한다.  
팀 공유나 협업 관점은 필요할 때 비교와 경계 설정을 위한 보조 문맥으로 다룬다.
