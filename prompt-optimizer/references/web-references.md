# 웹 검색 레퍼런스 (Web References)

분석 시 내장 원칙을 우선 적용하되, 다음 상황에서는 아래 URL을 `web_fetch`로 참조하여 최신 정보를 보완한다:

- 사용자의 모델에 대한 모델별 특화 가이드가 필요할 때
- 내장 원칙만으로 판단이 어려운 고급 기법이 논의될 때
- 사용자가 특정 출처의 best practice를 명시적으로 요청할 때

---

## 공식 프롬프트 엔지니어링 가이드 (1차 참조)

| 제공사 | 문서명 | URL |
|--------|--------|-----|
| Anthropic | Prompting best practices (Claude 4.x) | https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices |
| Anthropic | Prompt engineering overview | https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview |
| Anthropic | Extended thinking tips | https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/extended-thinking-tips |
| Anthropic | Long context tips | https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips |
| Anthropic | Reduce hallucinations | https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/reduce-hallucinations |
| OpenAI | Prompt engineering guide | https://platform.openai.com/docs/guides/prompt-engineering |
| OpenAI | GPT-4.1 Prompting guide | https://cookbook.openai.com/examples/gpt4-1_prompting_guide |
| OpenAI | GPT-5 Prompting guide | https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide |
| OpenAI | GPT-5.4 Prompt guidance | https://developers.openai.com/api/docs/guides/prompt-guidance |
| Google | Prompt design strategies (Gemini) | https://ai.google.dev/gemini-api/docs/prompting-strategies |
| Google | Gemini 3 prompting guide | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/start/gemini-3-prompting-guide |
| Google | Overview of prompting strategies | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/prompt-design-strategies |

## 오픈소스 모델 관련 (2차 참조 — 셀프호스팅 모델인 경우)

| 주제 | URL |
|------|-----|
| Meta Llama 공식 가이드 | https://www.llama.com/docs/how-to-guides/prompting/ |
| Qwen 프롬프팅 가이드 | https://qwen.readthedocs.io/en/latest/getting_started/concepts.html |
| DeepSeek 프롬프팅 | https://api-docs.deepseek.com/guides/prompting |
| Mistral 프롬프팅 가이드 | https://docs.mistral.ai/guides/prompting-capabilities/ |
| vLLM 공식 문서 | https://docs.vllm.ai/ |
| HuggingFace TGI 문서 | https://huggingface.co/docs/text-generation-inference/ |

## 업계 전문가 블로그 (3차 참조 — 심화 분석 시)

| 전문가 | 주제 | URL |
|--------|------|-----|
| Lilian Weng | Prompt Engineering 체계 정리 | https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/ |
| Lilian Weng | LLM Powered Autonomous Agents | https://lilianweng.github.io/posts/2023-06-23-agent/ |
| Simon Willison | Context Engineering 정의 | https://simonwillison.net/2025/jun/27/context-engineering/ |
| Simon Willison | Prompt Engineering 태그 (최신 글 모음) | https://simonwillison.net/tags/prompt-engineering/ |
| Andrej Karpathy | Context Engineering 선언 | https://x.com/karpathy/status/1937902205765607626 |
| promptingguide.ai | Context Engineering Guide | https://www.promptingguide.ai/guides/context-engineering-guide |

---

## 사용 방법

1. 사용자 모델이 **상용 API 모델**(Claude, GPT, Gemini)이면: 해당 제공사의 1차 참조 URL에서 `web_fetch`로 최신 가이드를 확인한다
2. 사용자 모델이 **오픈소스 셀프호스팅** 모델이면: 2차 참조에서 해당 모델의 공식 가이드를 확인하고, 서빙 프레임워크 문서도 참조한다
3. 사용자 모델이 **목록에 없는 모델**이면: `web_search`로 "[모델명] prompt engineering guide" 또는 "[모델명] prompting best practices"를 검색하여 공식 가이드를 찾는다
4. 심화 분석이 필요하면: 3차 참조의 전문가 자료를 활용한다