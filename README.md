![1395086217774633021](https://github.com/user-attachments/assets/6ba438de-90d6-4908-86a6-425378b0a2e9)

자동화 흐름을 정리하는 곳

## 주요 링크

- **포트폴리오 (Notion) :** https://existjup-qa.notion.site/AI-43d2ee71982d802c90d8d3725769ca3b
- **Playwright QA 자동화 레포 :** https://github.com/swissweden/qa-playwright-portfolio
- **청년 지원사업 마감 보드 레포 :** https://github.com/swissweden/youth-deadline-board
- **AI 작업 규칙 :** https://github.com/swissweden/swissweden/blob/main/AGENTS.md

## 사용하는 것들

**Gemini** (`gemini-3.5-flash-lite`)  
코드 보조, CI 실패 요약

**Groq** (`openai/gpt-oss-120b`)  
데이터 검수

**OpenRouter** (`particle-ai/particle-1:free`)  
주간 정합성 리뷰

**GitHub Actions, Pages, Discord Webhook, Notion**  
자동화, 배포, 알림, 기록 (Node.js 24, Playwright 1.66.1, axe-core 4.14.1)

**온통청년 API** (예정)  
정책 자동 수집

**Dependabot, CodeQL** (보류)  
의존성, 보안 분석 (GitHub 내장)

**LiteLLM** (보류)  
모델 통합, 장애 시 전환


## 자동화 구조

```mermaid
flowchart LR
    A[기획 초안 작성] --> B["직접 검토\nAGENTS.md"]
    B --> C["GitHub Actions\n테스트 수집 배포"]
    C --> D["Gemini\n실패 원인 요약"]
    C --> E["Groq\n이상 징후 보조 검수"]
    C --> F["온통청년 API (예정)\n자동 수집"]
    D --> G["OpenRouter\n주간 문서 코드 정합성 리뷰"]
    E --> G
    F --> G
    G --> H["GitHub Issues\n주간 리뷰 이슈"]
    H --> I["Notion\n포트폴리오 일지"]
```


