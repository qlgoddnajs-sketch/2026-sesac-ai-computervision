# Python Day 2 | 자료형 I와 아쿠아 응용 실습

- 학습일: 2026-12-23
- 학습 목표: 자료의 종류를 구별하고 값을 변환·계산·추출·정리해 하나의 결과로 출력한다.
- 자료: 수업의 Python 자료형 I (43쪽) 자체 요약. 강의 원본·이미지·원문 전체는 포함하지 않는다.
- 작성 상태: **AI 정리 및 AI 작성 코드**, Python 3.12.16 로컬 실행 확인. 학습자 직접 실행 및 실제 Colab 웹 환경 실행은 미확인.
- 모든 입력·금액·측정값은 가상 예시이며 실제 회원 기록이나 운동 처방이 아니다.

## 1. 개념 지도

Git/GitHub(변경 이력) → Day 1(변수·출력) → Day 2(자료형·변환·가공·출력) → 이후(조건문·반복문·자료구조·DB) → 분석·AI/CV.

| 개념 | 영어 원뜻 | 쉬운 설명 | 아쿠아 적용 |
|---|---|---|---|
| type, int, float, str, bool | type=종류, integer=정수, floating point=부동소수점, string=문자열, Boolean=참/거짓 | 값의 종류표 | 인원, 수온, ID, 참석 여부 |
| + - * / ** // % | add/subtract/multiply/divide, exponentiation, floor division, modulo | 합치기/차감/배수/나누기/거듭제곱/바닥 나눗셈/나머지 | 정원·수강료·조 편성 |
| += -= *= /= | augmented assignment, 복합 대입 | 계산 결과를 다시 저장 | 수강권 갱신 |
| round | 반올림 | 지정한 자리까지 반올림 | 수온 표시 |
| input / print | 입력 / 출력 | 값을 받아 화면에 보여주기 | 접수, 결과 표시 |
| int(), float(), str() | 자료형 변환 | 문자를 계산 가능한 숫자로 | 수강료 계산 |
| len() / in | length=길이 / 안에 | 글자 수/포함 확인 | 메모 검색 |
| index / slice | 색인 / 조각으로 자르다 | 한 위치/범위 추출 | 요일, ID |
| f-string / format | formatted string / 형식 | 문장 빈칸 채우기 | 개인 리포트 |
| method | 방법 | 문자에 적용하는 동작 | 이름·코드 표준화 |

### 주의점
- / 결과는 float. //는 바닥 방향 나눗셈으로 음수에서 단순 버림과 다르다.
- 괄호 → 거듭제곱 → 곱셈·나눗셈·몫·나머지 → 덧셈·뺄셈.
- 0.1+0.2는 근삿값으로 계산되므로 표시 또는 비교의 목적에 맞게 처리한다. math.isclose(), Decimal은 수업의 참고 내용이며 본 실습에는 사용하지 않았다.
- int()는 0 방향으로 소수부를 버린다. int("30.5")는 오류. float("30.5")는 가능.
- 문자열은 변경 불가(immutable). 메서드 결과를 다시 저장해야 한다.
- 인덱스는 0부터, 음수 인덱스 -1은 마지막 문자. 슬라이싱 끝은 미포함.
- CV 예고: 8비트 픽셀값 0~255를 예컨대 255로 나누면 0~1 범위 실수 표현. 모델별 전처리 규칙은 별도 확인. DICOM은 의료 영상 형식 예고이며 오늘 직접 다루지 않았다.
- 여러 줄 문자열·빈 문자열, 이스케이프(\n, \t), print의 sep/end도 복습. map은 참고 사항, 리스트/반복문의 본격 학습은 이후.

## 2. 개념별 아쿠아 코드 및 실제 출력

아래 출력은 예상이 아니라 Python에서 실행해 얻은 결과다.

### 2-1. 자료형 확인
자료형은 값에 붙은 종류표다. 회원 수는 정수, 수온은 실수, 이름은 문자열, 참석 여부는 참/거짓으로 표현한다.

```python
members = 8
temperature = 30.5
name = "회원A"
attended = True
print(type(members), type(temperature), type(name), type(attended))
print(45 + 1, "45" + "1")
print(7.5e3, 1e-4)
```

```text
<class 'int'> <class 'float'> <class 'str'> <class 'bool'>
46 451
7500.0 0.0001
```

### 2-2. 클래스 운영 계산
정원, 수강료, 그룹 나눔을 계산한다. 몫은 완성된 그룹, 나머지는 남은 인원이다.

```python
goal = 30
members = 8
fee = 100000
print(f"추가 모집: {goal - members}명")
print(f"현재 수강료 합계: {members * fee:,}원")
print(f"목표 대비: {members / goal:.1%}")
print("그룹/남은 인원:", 23 // 5, 23 % 5)
print("거듭제곱:", 3 ** 2)
print("괄호 없음/있음:", 40 + 50 + 60 / 3, (40 + 50 + 60) / 3)
```

```text
추가 모집: 22명
현재 수강료 합계: 800,000원
목표 대비: 26.7%
그룹/남은 인원: 4 3
거듭제곱: 9
괄호 없음/있음: 110.0 50.0
```

### 2-3. 수강권과 소수점
복합 대입은 계산한 값을 다시 변수에 넣는 방법. round는 결과 표시를 위한 반올림이지 오차 자체 제거가 아니다.

```python
tickets = 10
tickets -= 1
print(tickets)
tickets -= 1
print(tickets)
tickets += 5
print(tickets)
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(round((29.8 + 30.2 + 30.1) / 3, 1))
```

```text
9
8
13
0.30000000000000004
False
30.0
```

### 2-4. 문자열과 형 변환
따옴표 속 글자는 문자열이다. 입력은 문자열로 돌아오므로 숫자 계산 전 변환한다.

```python
notice = """아쿠아 클래스
준비물: 수영복, 수모, 수건"""
print(notice)
print("예약" + "완료", "=" * 5)
print(int("10") * int("25000"))
print(float("30.5"), str(10))
print(int(3.9), int(-3.9), round(3.9))
print("AQUA", "01", sep="-", end="!\n")
```

```text
아쿠아 클래스
준비물: 수영복, 수모, 수건
예약완료 =====
250000
30.5 10
3 -3 4
AQUA-01!
```

### 2-5. 문자열 검색
포함 검사와 글자 수는 문장의 모양을 검사한다. 키워드 존재는 의미나 건강 판정이 아니다.

```python
memo = "러닝 후 무릎 불편감과 피로를 느낌"
print("무릎" in memo, "어깨" in memo, len(memo))
print("AQUA" in "aqua")
```

```text
True False 19
False
```

### 2-6. 인덱싱과 슬라이싱
인덱스는 시작점에서 떨어진 칸 수. 슬라이싱은 시작:끝:간격이며 끝은 제외. 음수 간격은 역방향이다.

```python
week = "월화수목금토일"
print(week[0], week[2], week[-1])
print(week[0:3], week[-2:], week[::2])
print(week[::-1], week[-1::], week[-1::-1])
member_id = "AQ2026001"
print(member_id[:2], member_id[2:6], member_id[-3:])
```

```text
월 수 일
월화수 토일 월수금일
일토금목수화월 일 일토금목수화월
AQ 2026 001
```

### 2-7. 문자열 메서드
문자를 정리하고 나누고 결합한다. 원본은 변경되지 않으므로 재할당한다.

```python
name = "  회원A  "
name.strip()
print(f"[{name}]")
name = name.strip()
print(f"[{name}]")
print("aq2026001".upper(), "AQUA".lower())
print("010-0000-0000".replace("-", ""))
print("워킹,리커버리,스트레칭".split(","))
print("-".join("2026/12/23".split("/")))
print("AQ-001".find("-"), "출석,결석,출석".count("출석"))
filename = "AQUA_WALKING_001.mp4"
print(filename.startswith("AQUA"), filename.endswith(".mp4"))
```

```text
[  회원A  ]
[회원A]
AQ2026001 aqua
01000000000
['워킹', '리커버리', '스트레칭']
2026-12-23
2 2
True True
```

### 2-8. 출력 형식
f-string은 결과를 문장에 채워 넣고 숫자 형식을 지정한다. format은 다른 코드에서 만날 수 있는 참고 문법이다.

```python
rate = 8 / 10
amount = 250000
print(f"수강권 사용률: {rate:.1%}")
print(f"금액: {amount:,}원")
print(f"수온: {30.50:.2f}")
print(f"|{'AQ':<8}|{'AQ':>8}|{'AQ':^8}|")
print(f"|{42.5:>8.1f}|")
print("{}회".format(8))
```

```text
수강권 사용률: 80.0%
금액: 250,000원
수온: 30.50
|AQ      |      AQ|   AQ   |
|    42.5|
8회
```

### 슬라이싱 복습
| 식 (week = "월화수목금토일") | 결과 | 이유 |
|---|---|---|
| `week[-1]` | 일 | 뒤에서 한 글자 |
| `week[-1::]` | 일 | 마지막부터 정방향 끝까지 |
| `week[::-1]` | 일토금목수화월 | 전부 역방향 |
| `week[-1::-1]` | 일토금목수화월 | 마지막부터 역방향 |

### 메서드 단어장
upper=대문자, lower=소문자, strip=벗겨내다, replace=교체, split=분리, join=결합, find=찾다(-1이면 없음), count=횟수 세기, startswith=~로 시작, endswith=~로 끝.
파일명 끝의 .mp4 확인은 실제 영상 형식 검사가 아니다.

## 3. 통합 실습 — AQUA 회원 리포트
**문제:** 한 명의 수강권 사용량과 운동 시간을 계산하고 안내 문장을 만드는 반복 작업.
**입력 → 처리 → 출력:** 가상 회원 값 → 형식 통일/변환/슬라이싱/계산 → 텍스트 리포트.

```python
# AQUA 회원 리포트 — 가상 회원 한 명
name = "  회원A  ".strip()
member_id = "aq2026001".strip().upper()

total_sessions = int("10")
attendance = int("8")
exercise_time = int("50")
price = int("25000")
heart_before = int("85")
heart_after = int("78")

category = member_id[:2]
year = member_id[2:6]
number = member_id[-3:]

attendance_rate = attendance / total_sessions
remaining = total_sessions - attendance
total_time = attendance * exercise_time
total_price = total_sessions * price
heart_change = heart_after - heart_before

print("=" * 35)
print("AQUA 회원 리포트")
print(f"회원명: {name}")
print(f"회원 ID: {member_id}")
print(f"클래스: {category} | 가입 연도: {year} | 번호: {number}")
print(f"출석: {attendance}/{total_sessions}회")
print(f"남은 수강권: {remaining}회")
print(f"수강권 사용률: {attendance_rate:.1%}")
print(f"누적 운동 시간: {total_time}분")
print(f"총 수강료: {total_price:,}원")
print(f"운동 전후 심박수: {heart_before} → {heart_after} bpm")
print(f"심박수 변화: {heart_change} bpm")
print("=" * 35)
```
**[AI 실행 검증] 실제 콘솔 출력**

```text
===================================
AQUA 회원 리포트
회원명: 회원A
회원 ID: AQ2026001
클래스: AQ | 가입 연도: 2026 | 번호: 001
출석: 8/10회
남은 수강권: 2회
수강권 사용률: 80.0%
누적 운동 시간: 400분
총 수강료: 250,000원
운동 전후 심박수: 85 → 78 bpm
심박수 변화: -7 bpm
===================================
```
수강권 사용률은 구매 횟수 대비 출석 횟수라는 실습 가정이다. 센터의 실제 출석률·회원 유지율과 구분한다. 심박수 예시는 차이 계산이며 운동 효과나 건강 판정을 의미하지 않는다.

## 4. 실행 검증 및 오류
| 출석/구매 | 1회 분 | 단가(원) | 심박 전→후 | 사용률 | 잔여 | 누적 분 | 총액(원) | 차이 | 결과 |
|---|---:|---:|---|---:|---:|---:|---:|---:|---|
| 8/10 | 50 | 25,000 | 85→78 | 80.0% | 2 | 400 | 250,000 | -7 | 통과 |
| 0/10 | 50 | 25,000 | 80→80 | 0.0% | 10 | 0 | 250,000 | 0 | 통과 |
| 10/10 | 45 | 20,000 | 80→90 | 100.0% | 0 | 450 | 200,000 | 10 | 통과 |
| 9/12 | 40 | 15,000 | 90→85 | 75.0% | 3 | 360 | 180,000 | -5 | 통과 |

| 재현식 | 실제 오류 | 원인 | 수정식 → 실제 결과 |
|---|---|---|---|
| `"10" + 1` | `TypeError: can only concatenate str (not "int") to str` | 문자열과 정수의 덧셈 | `int("10") + 1` → `11` |
| `int("30.5")` | `ValueError: invalid literal for int() with base 10: '30.5'` | 소수점이 있는 문자열을 정수로 직접 변환 | `float("30.5")` → `30.5` |
| `"월화수목금토일"[7]` | `IndexError: string index out of range` | 존재하지 않는 인덱스 | `"월화수목금토일"[-1]` → `'일'` |
| `8 / 0` | `ZeroDivisionError: division by zero` | 0으로 나눌 수 없음 | `8 / 10` → `0.8` |

위 표는 AI 의도적 오류 재현이며 수업 중 본인이 겪은 오류가 아니다. 출석 12/구매 10의 범위 잘못된 값은 -2회를 출력하는 제한도 확인했다. 잘못된 입력을 차단하는 조건문과 예외 처리는 아직 구현하지 않았다. 데이터 저장 기능도 없다.

## 5. 복습과 다음 학습
1. 슬라이싱 세 표현의 결과를 종이에 먼저 적는다.
2. 통합 코드 출석 횟수 8→9로 수정하고 사용률, 잔여, 시간을 예측 후 실행한다.
3. Colab 입력 버전에서 가상 값을 바꿔 출력과 예상값을 비교한다.
4. 조건문, 예외 처리, 리스트/딕셔너리, 반복문을 배워 유효한 여러 회원 기록으로 확장한다.
5. Git으로 수정 전후를 비교한다.

**학습 인사이트:** 명령어를 개별로 암기하는 대신 문제 → 입력 → 필요한 처리 → 출력 → 테스트 순서로 조합한다. 이번 문서는 AI 도움으로 작성했으며 직접 이해한 내용·실행 기록은 추가할 예정이다.
