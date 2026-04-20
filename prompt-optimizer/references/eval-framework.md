# 평가 프레임워크 (Evaluation Framework)

11개 항목으로 프롬프트/스킬을 평가한다. 모든 항목을 기계적으로 나열하지 않고, 해당 프롬프트에 실제로 관련 있는 항목을 중심으로 깊이 있게 분석한다. 각 항목의 분석에서 전문가 원칙(W1~W5, K1~K5, S1~S5)을 진단 근거로 인용한다.

> 전문가 원칙의 상세 내용은 `references/expert-principles.md`를 참조한다.

---

## 1. 명확성과 구체성 (Clarity & Specificity)

프롬프트가 모호하지 않고 구체적인 지시를 담고 있는지 평가한다.

**핵심 원칙:**
- 모델은 마법 상자가 아니다 — 동료에게 보여줬을 때 혼란스러우면 AI도 혼란스럽다
- "간략하게 요약해줘"보다 "3문장 이하로 요약해줘"가 낫다
- 원하는 행동을 명시적으로 요청한다. 최신 모델들(Claude 4.x, GPT-4.1, Gemini 3)은 이전 세대보다 지시를 더 문자 그대로 따르는 경향이 있으므로, 암묵적 기대보다 명시적 지시가 중요하다
- **[W5]** "하지 말 것"보다 "해야 할 것"을 말하라
- **[S3]** 프로덕션 프롬프트는 일회성 질문이 아닌, 수백만 번 실행될 템플릿임을 염두에 둔다

**참조:**
- Anthropic: "Claude responds well to clear, explicit instructions."
- OpenAI GPT-4.1: "GPT-4.1 is trained to follow instructions more closely and more literally than its predecessors"
- Google Gemini 3: "Be precise and direct. Avoid unnecessary or overly persuasive language."

## 2. 구조와 포맷 (Structure & Formatting)

프롬프트의 구조가 잘 조직되어 있는지 평가한다.

**핵심 원칙:**
- XML 태그, 마크다운 헤딩, 또는 명확한 구분자를 사용하여 지시, 맥락, 데이터를 분리한다
- 하나의 프롬프트 내에서는 일관된 포맷을 유지한다 (XML과 마크다운을 혼용하지 않는다)
- 프롬프트의 구성 요소 배치 순서: 역할/맥락 → 배경 데이터 → 상세 지시 → 출력 포맷 → 예시
- 긴 맥락 데이터가 있는 경우, 질문이나 핵심 지시를 데이터 뒤에 배치한다 (특히 Gemini)
- **[S1]** 시스템 지시 / 검색된 지식 / 도구 결과 / 대화 히스토리를 구조적으로 분리한다
- **[S5]** 사용자 입력과 시스템 지시를 명확히 분리하여 prompt injection을 방어한다

**참조:**
- Anthropic: XML 태그를 활용한 구조화 권장
- OpenAI: 시스템 프롬프트 내 섹션 분리와 마크다운 헤딩 활용
- Google: "Use consistent structure. XML-style tags or Markdown headings are effective. Choose one format and use it consistently."

## 3. 맥락과 동기 부여 (Context & Motivation)

지시의 배경과 이유를 설명하고 있는지 평가한다.

**핵심 원칙:**
- 왜 그렇게 해야 하는지 설명하면 모델이 의도를 더 잘 이해한다
- 단순히 "이렇게 해"보다 "고객이 기술 용어를 모르기 때문에 쉬운 말로 설명해줘"가 효과적이다
- 역할(persona) 설정 시에도 그 역할이 왜 필요한지 맥락을 제공한다
- **[K1]** 프롬프트는 질문이 아니라 작업 환경 설계다 — 모델의 RAM에 무엇을 올릴지 결정하는 행위다
- **[K2]** 컨텍스트 적재는 과학(체계적 설계)이자 예술(모델 심리에 대한 직관)이다

**참조:**
- Anthropic: "Providing context or motivation behind your instructions can help Claude 4.x models better understand your goals"

## 4. 예시 활용 (Few-shot Examples)

적절한 예시가 포함되어 있는지, 예시의 품질은 적절한지 평가한다.

**핵심 원칙:**
- 복잡한 작업, 특정 포맷, 미묘한 톤이 필요한 경우 예시가 필수적이다
- **[W2]** 예시 선택은 의미적 유사성 기반으로, 배치는 다양성과 무작위성을 고려한다
- **[W2]** 예시 순서가 성능에 극적인 영향을 미친다 — 다수 레이블 편향과 최신성 편향을 피한다
- 예시는 원하는 행동뿐 아니라 원하지 않는 행동도 보여줄 수 있다
- **[W1]** 같은 예시 구성이 모델마다 다른 결과를 낳을 수 있다 — 실험이 필수다

**참조:**
- Anthropic: "Be vigilant with examples & details. Claude 4.x models pay close attention to details and examples."
- Google: "Make sure that the structure and formatting of few-shot examples are the same to avoid responses with undesired formats."

## 5. 추론 유도 (Reasoning & Thinking)

모델의 추론 과정을 적절히 유도하고 있는지 평가한다.

**핵심 원칙:**
- **[W3]** CoT는 복잡한 추론 + 대형 모델에서 효과적이다. 단순 작업에서는 토큰만 낭비한다
- **[W3]** Zero-shot CoT("단계별로 생각해봐")는 간편하지만, Few-shot CoT(추론 예시 제공)가 더 안정적이다
- **[W4]** 여러 출력을 샘플링하고 다수결로 선택하면 신뢰도가 높아진다 (Self-consistency)
- 최신 모델의 extended thinking 기능이 수동 CoT보다 효과적일 수 있다
- **[K5]** 하나의 접근이 실패하면 다른 프레이밍을 시도한다 — 프롬프팅은 기술보다 창의성이다

**참조:**
- Anthropic: Extended thinking이 수동 CoT보다 일반적으로 더 효과적
- OpenAI: Reasoning 모델에게는 고수준 지침만 주고 세부는 모델에게 맡기는 것이 효과적

## 6. 출력 제어 (Output Control)

출력 형식, 길이, 톤이 명확히 정의되어 있는지 평가한다.

**핵심 원칙:**
- 원하는 출력 형식을 명시한다 (JSON, 마크다운, 불릿 포인트, 표 등)
- 길이 제약이 있으면 구체적 숫자로 명시한다
- 톤과 스타일 지시는 "전문적"같은 모호한 표현보다 구체적 형용사나 예시로 전달한다
- 구조화된 출력이 필요하면 JSON Schema나 템플릿을 제공한다
- 최신 모델(Claude 4.x, Gemini 3)은 기본적으로 간결한 응답을 하므로, 장문이 필요하면 명시적으로 요청해야 한다

**참조:**
- Anthropic: Prefill 기법으로 응답의 시작 부분을 지정할 수 있음
- OpenAI: Response format 파라미터와 JSON mode 활용
- Google Gemini 3: "By default, Gemini 3 is less verbose. If you require a more conversational response, you must explicitly request it."

## 7. 에지 케이스 및 가드레일 (Edge Cases & Guardrails)

예외 상황 처리와 안전장치가 마련되어 있는지 평가한다.

**핵심 원칙:**
- 입력이 불완전하거나 모호한 경우 모델이 어떻게 행동해야 하는지 정의한다
- "하지 말 것" 지시(부정 제약)는 프롬프트 후반부에 배치한다 (특히 Gemini)
- 환각(hallucination) 방지: "모르면 모른다고 해"보다 구체적인 폴백 행동을 지정한다
- 민감한 주제나 범위 밖 요청에 대한 처리 방침을 포함한다

**참조:**
- Anthropic: 할루시네이션 감소, 일관성 향상, 탈옥 방지 가이드 제공
- OpenAI: "Verify with high confidence. If you cannot verify, state 'No Info' and STOP." 패턴
- Google: "IF context is empty or lacks necessary data: DO NOT attempt to generate a solution. Output a polite request for the missing information."

## 8. 프롬프트 체이닝 및 모듈화 (Chaining & Modularity)

복잡한 작업이 적절히 분해되어 있는지 평가한다.

**핵심 원칙:**
- 하나의 프롬프트에 너무 많은 작업을 넣지 않는다
- **[K4]** 복잡한 작업을 제어 흐름으로 분해하고, 각 단계의 컨텍스트 윈도우를 적절히 채운다
- 각 단계의 출력이 다음 단계의 입력으로 자연스럽게 이어지도록 설계한다
- **[S1]** 컨텍스트의 4요소(시스템 지시, 검색 지식, 도구 결과, 대화 히스토리) 간의 동적 조율을 설계한다
- 재사용 가능한 모듈로 분리하면 유지보수와 디버깅이 쉬워진다

**참조:**
- Anthropic: Prompt chaining으로 복잡한 작업을 단계별로 처리
- OpenAI: 에이전틱 워크플로우에서 작업 분해와 TODO 추적 권장

## 9. 스킬 전용: 트리거 설명 품질 (Skill Description Quality)

스킬의 description 필드가 트리거 정확도를 높이도록 작성되어 있는지 평가한다. 시스템 프롬프트에는 해당하지 않는다.

**핵심 원칙:**
- 스킬 description은 언제 트리거되어야 하는지를 명확히 설명해야 한다
- 단순히 "무엇을 하는지"뿐 아니라 "어떤 상황에서 사용해야 하는지"를 포함한다
- Claude는 스킬을 "과소 트리거"하는 경향이 있으므로, description을 약간 적극적(pushy)으로 작성한다
- 구체적인 키워드, 파일 확장자, 사용자 표현 패턴을 포함한다

## 10. 컨텍스트 엔지니어링 (Context Engineering)

프롬프트 전체가 모델의 컨텍스트 윈도우를 효율적으로 활용하는지 평가한다.

**핵심 원칙:**
- **[K3]** 정보의 과부족 모두 해롭다 — 적정 수준을 찾는 것 자체가 비자명한 문제다
- **[K1]** LLM은 CPU, 컨텍스트 윈도우는 RAM — 작업 메모리를 최적으로 설계한다
- **[S1]** 4요소(시스템 지시, 검색 지식, 도구 결과, 대화 히스토리)가 모두 적절히 구성되어 있는지 점검한다
- **[S4]** 모델 간 차이를 고려한다 — 한 모델에 최적화된 컨텍스트 구성이 다른 모델에서는 실패할 수 있다
- 긴 컨텍스트의 경우 압축(compacting) 전략이 있는가

**참조:**
- Anthropic: 긴 컨텍스트 팁, 컨텍스트 윈도우 관리 가이드 제공
- Google: "Place your specific instructions at the end of the prompt, after the data context."

## 11. 표현 품질 (Language Quality)

프롬프트 내의 문법적 오류, 오탈자, 부자연스러운 문맥 표현을 점검한다. LLM은 프롬프트의 표현을 그대로 학습 신호로 받아들이기 때문에, 프롬프트 자체의 언어 품질이 출력 품질에 직접 영향을 미친다.

**점검 범위:**

**(a) 문법 오류 및 오탈자**
- 맞춤법, 띄어쓰기, 문장 부호 오류
- 영문 프롬프트의 경우: 주어-동사 불일치, 시제 혼용, 관사 누락 등
- 한글 프롬프트의 경우: 조사 오용, 어미 불일치, 외래어 표기 오류 등
- 기술 용어의 일관성: 같은 개념을 여러 표현으로 혼용하고 있는지 (예: "temperature"와 "템퍼레쳐"를 섞어 쓰기)

**(b) 문맥적 부적절 표현**
- 모순되는 지시: 앞에서 "간결하게"라고 하고 뒤에서 "상세히 설명하라"고 하는 경우
- 모호한 지시어: "적절히", "필요하면", "가능한 한" 등 해석의 여지가 넓은 표현
- 톤의 불일치: 전체적으로 격식체인데 일부만 구어체인 경우, 또는 그 반대
- 불필요한 중복: 같은 지시를 다른 문장으로 반복하여 컨텍스트를 낭비하는 경우
- 논리적 순서 문제: 아직 정의하지 않은 개념을 먼저 참조하는 경우

**(c) 다국어 프롬프트 특이사항**
- 한국어/영어 혼용 시 일관된 규칙이 있는지 (예: 기술 용어만 영어로, 나머지는 한국어)
- 번역투 문장: 영어 구조를 그대로 한국어로 옮긴 부자연스러운 표현
- 존댓말/반말 혼용: 시스템 프롬프트 내에서 경어 수준이 통일되어 있는지

**교정 방식:**
- 문제가 있는 원문을 인용하고, 바로 옆에 수정안을 제시한다
- 단순 오탈자는 별도 설명 없이 수정만 표시한다
- 문맥적 문제는 왜 그것이 모델 성능에 영향을 미칠 수 있는지 간단히 설명한다
- 최종 MD 파일 생성 시 모든 교정 사항을 자동으로 반영한다