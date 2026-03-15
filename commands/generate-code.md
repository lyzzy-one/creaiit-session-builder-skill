# /crai-session:code

## 명령어 설명
세션 기획에 맞는 실습 코드를 생성합니다.
복사-실행 가능한 품질로, 오류 없이, 단계별로 제공합니다.

---

## 사용법

```
/crai-session:code
```

필요한 정보:
- 세션 기획안 (PDF 또는 텍스트)
- 사용할 기술/라이브러리
- 학회원 수준
- (선택) 기존 GitHub 레포

---

## 실행 내용

### 1. 코드 구조 설계
- 학회원 수준에 맞는 파일 구조 결정
- 단계별 코드 공개 전략 수립

### 2. 핵심 코드 작성
- 실습 목표에 맞는 코드 생성
- 에러 처리 포함
- 친절한 출력 메시지

### 3. 보조 파일 작성
- README.md
- requirements.txt
- .env.example
- .gitignore

### 4. 코드 검증
- 문법 오류 확인
- API 호출 구조 확인
- 실행 흐름 확인

---

## 산출물

### 파일 구조

```
session-code/
├── main.py              # 메인 실습 코드
├── step1_setup.py       # (선택) 단계별 파일
├── step2_api.py         # (선택) 단계별 파일
├── step3_complete.py    # (선택) 완성 코드
├── requirements.txt     # 패키지 목록
├── .env.example         # 환경변수 템플릿
├── .gitignore           # Git 제외 파일
└── README.md            # 실행 가이드
```

### 코드 스타일 규칙

1. **주석 포함**
   - 각 섹션 시작에 목적 설명
   - 핵심 라인에 역할 설명

2. **에러 처리**
   - API 키 누락 시 친절한 안내
   - 네트워크 오류 처리
   - 잘못된 입력 처리

3. **출력 형식**
   - 이모지로 상태 표시
   - 구분선으로 가독성 확보

---

## 입력 예시

```
/crai-session:code

세션: OpenAI API 입문
기술: Python, OpenAI API, requests, dotenv
수준: 입문자 (파이썬 기초만 아는 수준)
시간: 1시간 30분

실습 내용:
1. API 키 설정하기
2. ChatGPT에 질문 보내기
3. 응답 받아서 출력하기
4. (보너스) 대화 이어가기
```

---

## 출력 예시

````markdown
# 실습 코드

## 파일 구조
```
openai-session/
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## main.py

```python
"""
CRAI+IT OpenAI API 입문 세션
실습 코드: ChatGPT API 첫 호출
"""

# ============================================
# Step 1: 필요한 라이브러리 불러오기
# ============================================
import os
import sys
from dotenv import load_dotenv

# OpenAI 공식 라이브러리
from openai import OpenAI

# ============================================
# Step 2: API 키 설정
# ============================================
# .env 파일에서 환경변수 로드
load_dotenv()

# API 키 가져오기
api_key = os.getenv("OPENAI_API_KEY")

# API 키가 없으면 안내 메시지 출력 후 종료
if not api_key:
    print("❌ 오류: OPENAI_API_KEY가 설정되지 않았습니다.")
    print()
    print("📝 해결 방법:")
    print("   1. .env.example 파일을 .env로 복사하세요")
    print("   2. .env 파일을 열어 실제 API 키를 입력하세요")
    print("   3. 이 코드를 다시 실행하세요")
    sys.exit(1)

print(f"✅ API 키 로드 완료: {api_key[:8]}...")

# ============================================
# Step 3: OpenAI 클라이언트 생성
# ============================================
client = OpenAI(api_key=api_key)
print("✅ OpenAI 클라이언트 준비 완료")

# ============================================
# Step 4: ChatGPT에게 질문하기
# ============================================
print()
print("=" * 50)
print("🤖 ChatGPT에게 질문을 보냅니다...")
print("=" * 50)

# 질문 내용 (여기를 수정해보세요!)
user_question = "파이썬이 뭐야? 한 문장으로 설명해줘."

try:
    # API 호출
    response = client.chat.completions.create(
        model="gpt-4o-mini",  # 사용할 모델
        messages=[
            {
                "role": "user",
                "content": user_question
            }
        ],
        max_tokens=200  # 최대 응답 길이
    )

    # 응답에서 내용 추출
    answer = response.choices[0].message.content

    # 결과 출력
    print()
    print("📤 질문:", user_question)
    print()
    print("📥 ChatGPT 답변:")
    print("-" * 50)
    print(answer)
    print("-" * 50)

except Exception as e:
    print(f"❌ 오류 발생: {e}")
    print()
    print("💡 확인해보세요:")
    print("   - API 키가 유효한가요?")
    print("   - 인터넷 연결이 되어있나요?")
    print("   - API 크레딧이 남아있나요?")

# ============================================
# Step 5: 완료 메시지
# ============================================
print()
print("✨ 실습 완료!")
print("💡 user_question 변수를 수정해서 다른 질문도 해보세요.")
```

---

## requirements.txt

```
openai==1.12.0
python-dotenv==1.0.0
```

---

## .env.example

```bash
# ============================================
# CRAI+IT 세션 환경변수 설정
# ============================================
# 이 파일을 .env로 복사한 후 실제 값을 입력하세요
#
# 1. 터미널에서: cp .env.example .env
# 2. .env 파일을 열어서 아래 값을 수정하세요
# ============================================

# OpenAI API 키 (필수)
# https://platform.openai.com/api-keys 에서 발급
OPENAI_API_KEY=sk-여기에-실제-API-키-입력
```

---

## .gitignore

```
# 환경변수 (절대 커밋하면 안 됨!)
.env

# Python
__pycache__/
*.py[cod]
.Python
venv/
.venv/

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

---

## README.md

```markdown
# CRAI+IT OpenAI API 입문 세션

ChatGPT API를 처음 사용해보는 실습 코드입니다.

## 🚀 빠른 시작

### 1. 저장소 클론
\`\`\`bash
git clone [레포 URL]
cd openai-session
\`\`\`

### 2. 패키지 설치
\`\`\`bash
pip install -r requirements.txt
\`\`\`

### 3. API 키 설정
\`\`\`bash
cp .env.example .env
\`\`\`
`.env` 파일을 열어 실제 API 키 입력

### 4. 실행
\`\`\`bash
python main.py
\`\`\`

## 📁 파일 설명
- `main.py`: 메인 실습 코드
- `.env.example`: 환경변수 템플릿
- `requirements.txt`: 필요 패키지

## ❓ 문제 해결

**"OPENAI_API_KEY가 설정되지 않았습니다"**
→ `.env` 파일에 API 키가 제대로 입력되었는지 확인

**"openai 모듈을 찾을 수 없습니다"**
→ `pip install -r requirements.txt` 실행

## 📚 다음 단계
- 다양한 질문 시도해보기
- 대화 기록 유지하는 챗봇 만들기
- 시스템 프롬프트 활용하기
```
````
