![1395086217774633021](https://github.com/user-attachments/assets/6ba438de-90d6-4908-86a6-425378b0a2e9)

여러 AI 모델과 설계, 검증, 자동화 흐름을 정리하는 공간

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

## 사용 AI 및 도구

- Gemini : 초안, 코드 보조, QA CI 실패 원인 분석 (gemini-3.5-flash-lite)
- Groq : 청년 지원사업 데이터 의미적 이상 징후 보조 검수 (openai/gpt-oss-120b)
- OpenRouter : 주간 문서, 코드 정합성 리뷰 이슈 생성 (particle-ai/particle-1:free)
- 피클 : 정리, 기록 보조
- Discord Webhook : 마감 D-3 알림 자동 발송
- 온통청년 API : 청년 정책 자동 수집 (예정)
- LiteLLM : 통합 호출, 장애 시 전환 (보류)
- GitHub Actions, GitHub Pages, Playwright (1.66.1), axe-core (4.14.1), TypeScript, Node.js (24), Notion

## 주요 링크

- **포트폴리오 (Notion) :** https://existjup-qa.notion.site/AI-43d2ee71982d802c90d8d3725769ca3b
- **Playwright QA 자동화 :** https://github.com/swissweden/qa-playwright-portfolio
- **청년 지원사업 마감 보드 :** https://github.com/swissweden/youth-deadline-board
- **마감 보드 사이트 :** https://swissweden.github.io/youth-deadline-board/
- **AI 작업 규칙 :** https://github.com/swissweden/swissweden/blob/main/AGENTS.md
