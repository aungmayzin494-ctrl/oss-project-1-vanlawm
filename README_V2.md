# OSS Project 2 — Vertical Shooter V2

## 1. 프로젝트 소개

Python과 Pygame을 이용하여 구현한 종스크롤 슈팅 게임입니다. OSS Project 1의 기존 기능을 기반으로 OSS Project 2에서는 다른 개발자와 협업하여 새로운 기능을 추가하고 코드 리뷰 및 수정 과정을 진행하였습니다.

## 2. 협업 정보

- GitHub ID: vanlawm-kima
- 협업자: aungmayzin494-ctrl
- 협업 방식: Issue 생성, Fork, Branch, Pull Request, Code Review 및 Merge

## 3. 내 저장소에 추가할 기능 (Maintainer)

| 기능 | Issue | Pull Request |
|---|---|---|
| B 키 폭탄 기능 | #5 | #6 |
| 스페이스 키 연속 발사 기능 | #7 | #8 |

### B 키 폭탄 기능

- B 키를 누르면 화면의 적을 제거하는 게임 기능
- 한 판에 최대 3회 사용 가능
- 남은 사용 횟수를 화면에 표시
- 게임 재시작 시 사용 횟수 초기화

### 연속 발사 기능

- 스페이스바를 누르고 있으면 연속 발사
- 키를 놓으면 연속 발사 중단

## 4. 외부 저장소 기여 (Contributor)

기여 저장소: https://github.com/aungmayzin494-ctrl/pygame-shooter

### 기여 1 — 난이도 선택 기능

- Easy, Normal, Hard 난이도 선택
- 난이도별 적 이동 속도 및 생성 간격 적용
- 코드 리뷰에 따라 기존 상수 재사용 및 불필요한 import 제거

PR: https://github.com/aungmayzin494-ctrl/pygame-shooter/pull/11

### 기여 2 — 연속 발사 기능

- 스페이스바를 누르고 있을 때 연속 발사
- 일정한 발사 간격 적용
- 코드 리뷰에 따라 중복 메서드 삭제, 공백 및 줄바꿈 형식 수정

PR: https://github.com/aungmayzin494-ctrl/pygame-shooter/pull/12

## 5. 코드 리뷰 및 테스트

- 협업자의 Pull Request 코드 검토 및 수정 요청
- 외부 저장소 기여에 대한 리뷰 피드백 반영
- 수정 사항을 별도 커밋으로 관리
- 병합 전 기능별 테스트 진행 예정

## 6. 실행 방법

Python 및 Pygame 설치 후 다음 명령어를 실행합니다.

```bash
python3 main.py
```

## 7. 생성형 AI 사용

생성형 AI 사용 내역은 AI_USAGE.md에 기록하였습니다.

## 8. 협업 진행 상태

현재 리뷰 수정 및 재검토를 진행 중이며, 최종 병합과 통합 테스트 후 문서를 업데이트할 예정입니다.
