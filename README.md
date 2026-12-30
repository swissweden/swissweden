![1395086217774633021](https://github.com/user-attachments/assets/6ba438de-90d6-4908-86a6-425378b0a2e9)

여러 AI 모델과 GitHub, Notion을 연결해 설계, 검증, 자동화 흐름을 운영하는 작업 공간

## AI 협업 및 자동화 구조

```mermaid
flowchart LR
    A[기획 / 초안 작성] --> B[직접 검토 / AGENTS.md]
    B --> C[GitHub Actions\n테스트 / 수집 / 배포]
    C --> D[Gemini\n실패 원인 요약]
    C --> E[Groq\n데이터 교차 검수]
    C --> F["온통청년 API (예정)\n자동 수집"]
    D --> G["OpenRouter / LiteLLM (예정)\n통합 호출 / 전체 리뷰"]
    E --> G
    F --> G
    G --> H[Notion 포트폴리오 / 일지]
```

## 작업 환경 및 도구

| 구분 | 도구 | 역할 | 상태 |
| --- | --- | --- | --- |
| AI 모델 | Gemini | 초안, 코드 보조, QA CI 실패 원인 분석 | 사용 중 |
| AI 모델 | Groq | 청년 지원사업 데이터 교차 검수 | 사용 중 |
| AI 비서 | 피클 | 정리, 기록 보조 | 사용 중 |
| 모델 통합 | OpenRouter / LiteLLM | 여러 모델 통합 호출, 전환, 전체 구조 리뷰 | 예정 |
| 자동화 / 배포 | GitHub Actions, GitHub Pages | 테스트, 스케줄 수집, 정적 사이트 배포 | 사용 중 |
| 외부 데이터 | 온통청년 Open API | 청년 정책, 지원사업 자동 수집 | 예정 |
| 테스트 / 문서 | Playwright, TypeScript, Notion | E2E / API / 접근성 테스트 및 기록 | 사용 중 |

## 주요 링크

- **Playwright QA 자동화 :** https://github.com/swissweden/qa-playwright-portfolio
- **청년 지원사업 마감 보드 :** https://github.com/swissweden/youth-deadline-board
- **마감 보드 사이트 :** https://swissweden.github.io/youth-deadline-board/
- **AI 작업 규칙 :** https://github.com/swissweden/swissweden/blob/main/AGENTS.md
