![1395086217774633021](https://github.com/user-attachments/assets/6ba438de-90d6-4908-86a6-425378b0a2e9)

Playwright · TypeScript 기반 QA 자동화와 AI 검증 흐름을 정리하는 공간

## AI 협업 및 검증 흐름

```mermaid
flowchart LR
    A[요구사항 · AI 초안] --> B[직접 검토 · 예외 보완]
    B --> C[로컬 실행 검증]
    C --> D[GitHub Actions\napi · ui · a11y]
    D --> E[QA 작업 일지 기록]
```

## 주요 링크

- QA 자동화 저장소 : https://github.com/swissweden/qa-playwright-portfolio
- AI 작업 규칙 (AGENTS.md) : https://github.com/swissweden/qa-playwright-portfolio/blob/main/AGENTS.md
