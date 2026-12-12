# YouTube Prompt Generator

Standalone Python 3.9+ CLI. No API keys or third-party packages are required. Generates a structured prompt for a short-form production brief; it does not generate a script through an AI service or render a video.

```sh
python prompt_generator.py "콘텐츠 주제" --audience "초보자" --seconds 30 --language ko
python prompt_generator.py --self-test
```

Supported languages: ko/en. Duration: 5–180 seconds (tool validation range, not a platform policy guarantee). Output is JSON. Review the generated prompt and any subsequent AI output before use.

## 한국어

주제·타깃·길이를 입력하면 대본, 훅, 컷 구성, 제목, 설명, 썸네일, CTA를 요청하는 프롬프트를 생성합니다. 외부 API 없이 실행할 수 있습니다. 자체 테스트 코드를 포함하지만 GitHub CI 결과는 아직 검증하지 않았습니다.

Repository-wide licensing is not yet established.
