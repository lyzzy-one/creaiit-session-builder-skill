# 실습 코드 준비 원칙

## 목적
세션에서 사용할 코드를 오류 없이, 복사-실행 가능한 품질로 준비한다.

---

## 1. 코드 설계 핵심 원칙

### 원칙 1: 실행 가능성 최우선
- 모든 코드는 복사-붙여넣기 후 즉시 실행 가능해야 함
- 가상의 함수, placeholder 변수 금지
- 실제 API 키만 넣으면 동작하는 수준

### 원칙 2: 점진적 복잡도
```
Step 1: 최소 동작 코드 (5-10줄)
Step 2: 기능 추가 (+10-15줄)
Step 3: 완성 코드 (전체)
```
한 번에 전체 코드 던지지 않음. 단계별로 쌓아가며 이해시킴.

### 원칙 3: 에러 방지 설계
- 흔한 실수 지점에 명시적 에러 메시지 추가
- API 키 누락 시 친절한 안내 출력
- 네트워크 에러 등 외부 요인 처리

### 원칙 4: 복붙 친화적 포맷
- 들여쓰기 일관성 (spaces 4칸)
- 불필요한 빈 줄 최소화
- 긴 줄은 80자 내외로 줄바꿈

---

## 2. 오류 최소화 체크리스트

### 실행 전 검증 (필수)
- [ ] import 문이 모두 존재하는 패키지인가?
- [ ] 변수명 오타 없는가?
- [ ] 함수 호출 시 필수 파라미터 모두 있는가?
- [ ] 파일 경로가 OS 독립적인가? (pathlib 사용)
- [ ] API 응답 구조가 실제와 일치하는가?

### 환경 관련 검증
- [ ] Python 버전 호환성 (3.8+ 권장)
- [ ] 필요한 패키지가 requirements.txt에 있는가?
- [ ] 환경변수 로드 로직이 있는가?
- [ ] .env.example에 필요한 키가 모두 있는가?

### API 관련 검증
- [ ] API 엔드포인트 URL이 최신인가?
- [ ] 인증 방식이 올바른가? (Bearer, API-Key 등)
- [ ] Rate limit 고려했는가?
- [ ] 응답 에러 처리가 있는가?

---

## 3. 파일 구조 설계

### 최소 구조 (입문자용)
```
session-code/
├── main.py              # 모든 코드 한 파일
├── requirements.txt     # 필요 패키지
├── .env.example         # 환경변수 템플릿
└── README.md            # 실행 방법
```

### 표준 구조 (초급자용)
```
session-code/
├── main.py              # 메인 실행 파일
├── config.py            # 설정 및 환경변수
├── utils.py             # 유틸리티 함수
├── requirements.txt
├── .env.example
└── README.md
```

### 프로젝트 구조 (중급자용)
```
session-code/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   │   └── client.py
│   └── utils/
│       └── helpers.py
├── tests/
│   └── test_main.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## 4. 필수 파일 템플릿

### requirements.txt 작성 규칙
```
# 버전 고정으로 재현성 확보
requests==2.31.0
python-dotenv==1.0.0
openai==1.12.0

# 버전 범위 (호환성 필요시)
# requests>=2.28.0,<3.0.0
```

### .env.example 작성 규칙
```bash
# ===========================================
# CRAI+IT 세션 환경변수 설정
# 이 파일을 .env로 복사한 후 실제 값을 입력하세요
# ===========================================

# OpenAI API (필수)
OPENAI_API_KEY=sk-your-api-key-here

# 기타 API (선택)
# ANTHROPIC_API_KEY=your-key-here
```

### README.md 필수 섹션
```markdown
# 세션명

## 빠른 시작
1. 저장소 클론
2. 패키지 설치: `pip install -r requirements.txt`
3. `.env.example`을 `.env`로 복사 후 API 키 입력
4. 실행: `python main.py`

## 실습 단계
- Step 1: [설명]
- Step 2: [설명]

## 문제 해결
- API 키 오류 시: [해결법]
- 패키지 설치 오류 시: [해결법]

## 참고 자료
- [공식 문서 링크]
```

---

## 5. 단계별 코드 공개 전략

### 세션 전 (GitHub 레포)
- 빈 프로젝트 구조만 공개
- README에 사전 준비 사항만 안내
- `.env.example`과 `requirements.txt`만 포함

### 세션 중 (라이브 코딩)
```python
# Step 1: 기본 설정 (세션 시작 5분)
import os
from dotenv import load_dotenv
load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")
print(f"API 키 로드 완료: {api_key[:10]}...")

# Step 2: API 호출 (세션 20분 경과)
# [이 시점에 다음 코드 공개]

# Step 3: 응답 처리 (세션 35분 경과)
# [이 시점에 다음 코드 공개]
```

### 세션 후 (GitHub 업데이트)
- 전체 완성 코드 공개
- 주석 보강
- 추가 예제 코드 포함
- 확장 과제 안내

---

## 6. 흔한 실수 방지 코드 패턴

### API 키 검증
```python
import os
import sys
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    print("❌ 오류: OPENAI_API_KEY가 설정되지 않았습니다.")
    print("📝 해결 방법:")
    print("   1. .env.example 파일을 .env로 복사하세요")
    print("   2. .env 파일에 실제 API 키를 입력하세요")
    sys.exit(1)

print(f"✅ API 키 로드 완료: {api_key[:8]}...")
```

### API 호출 에러 처리
```python
import requests

def call_api(prompt):
    try:
        response = requests.post(
            "https://api.openai.com/v1/chat/completions",
            headers={"Authorization": f"Bearer {api_key}"},
            json={
                "model": "gpt-4o-mini",
                "messages": [{"role": "user", "content": prompt}]
            },
            timeout=30
        )
        response.raise_for_status()
        return response.json()

    except requests.exceptions.Timeout:
        print("❌ 오류: API 응답 시간 초과 (30초)")
        print("💡 네트워크 상태를 확인하거나 잠시 후 다시 시도하세요")
        return None

    except requests.exceptions.HTTPError as e:
        if response.status_code == 401:
            print("❌ 오류: API 키가 유효하지 않습니다")
        elif response.status_code == 429:
            print("❌ 오류: API 호출 한도 초과")
            print("💡 잠시 기다린 후 다시 시도하세요")
        else:
            print(f"❌ API 오류: {e}")
        return None
```

### 결과 출력 포맷
```python
def print_result(result):
    """세션에서 보기 좋게 결과 출력"""
    print("\n" + "="*50)
    print("📤 API 응답 결과")
    print("="*50)

    if result and "choices" in result:
        content = result["choices"][0]["message"]["content"]
        print(content)
    else:
        print("결과를 가져오지 못했습니다.")

    print("="*50 + "\n")
```

---

## 7. 테스트 실행 프로토콜

코드 작성 후 반드시 수행:

1. **새 터미널에서 실행**
   - 기존 환경변수 영향 제거

2. **requirements.txt로 설치**
   ```bash
   pip install -r requirements.txt
   ```

3. **실제 API 키로 테스트**
   - mock 데이터가 아닌 실제 호출

4. **에러 시나리오 테스트**
   - API 키 없을 때
   - 잘못된 입력일 때
   - 네트워크 끊겼을 때

5. **출력 확인**
   - 예상 결과와 일치하는지
   - 에러 메시지가 친절한지
