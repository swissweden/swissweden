![1395086217774633021](https://github.com/user-attachments/assets/6ba438de-90d6-4908-86a6-425378b0a2e9)

여러 AI 모델과 GitHub, Notion을 연결해 설계, 검증, 자동화 흐름을 운영하는 작업 공간

## 자동화 구조

```mermaid
flowchart LR
    A[기획 초안 작성] --> B["직접 검토\nAGENTS.md"]
    B --> C["GitHub Actions\n테스트 수집 배포"]
    C --> D["Gemini\n실패 원인 요약"]
    C --> E["Groq\n데이터 교차 검수"]
    C --> F["온통청년 API (예정)\n자동 수집"]
    D --> G["OpenRouter LiteLLM (예정)\n통합 호출 전체 리뷰"]
    E --> G
    F --> G
    G --> H["Notion\n포트폴리오 일지"]
```

## 사용 AI 및 도구

- Gemini (초안, 코드 보조, QA CI 실패 원인 분석)
- Groq (청년 지원사업 데이터 교차 검수)
- 피클 (정리, 기록 보조)
- OpenRouter, LiteLLM (통합 호출, 전환, 전체 구조 리뷰, 예정)
- 온통청년 API (청년 정책 자동 수집, 예정)
- GitHub Actions, GitHub Pages, Playwright, TypeScript, Notion

## 주요 링크

- **포트폴리오 (Notion) :** https://existjup-qa.notion.site/AI-43d2ee71982d802c90d8d3725769ca3b
- **Playwright QA 자동화 :** https://github.com/swissweden/qa-playwright-portfolio
- **청년 지원사업 마감 보드 :** https://github.com/swissweden/youth-deadline-board
- **마감 보드 사이트 :** https://swissweden.github.io/youth-deadline-board/
- **AI 작업 규칙 :** https://github.com/swissweden/swissweden/blob/main/AGENTS.md
