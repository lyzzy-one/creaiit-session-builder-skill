# CRAI+IT 세션 기획 및 코드 준비 스킬

AI창업학회 CRAI+IT의 실습 세션을 기획하고, 오류 없는 코드를 준비하며, 발표 스크립트까지 생성하는 Claude Code 스킬입니다.

## 설치

```bash
# 이 폴더를 ~/.claude/skills/ 에 복사
cp -r crai-session-skill ~/.claude/skills/
```

## 명령어

| 명령어 | 설명 |
|--------|------|
| `/crai-session:full-prep` | 전체 준비 (목표→코드→스크립트→보강) |
| `/crai-session:plan` | 세션 목표와 흐름 정리 |
| `/crai-session:code` | 실습 코드 생성 |
| `/crai-session:script` | 발표 스크립트 생성 |
| `/crai-session:review` | 자료 검토 및 보강 제안 |
| `/crai-session:preview` | 예습자료 생성 |

## 입력 자료

- 세션 기획안 PDF
- 슬라이드 PDF
- GitHub 레포 URL
- 예습자료
- 추가 요구사항 텍스트

## 산출물

- 세션 목표 요약
- 세션 흐름표
- 실습 코드 (main.py, requirements.txt, .env.example, README.md)
- 발표 스크립트 (짧은/상세 버전)
- 자료 보강 제안

## 라이선스

CRAI+IT 내부 사용
