# Python Day 3 — Python 자료형 II
학습일: 2026-12-24 | 개념 요약 및 가상 데이터 실습

> 강의자료 41쪽을 바탕으로 재정리한 학습 노트. 실습 코드는 AI가 작성·로컬 Python에서 검증했으며 본인 직접 실행 여부는 미확인. 강의 원문은 포함하지 않았다.

## 1. 핵심 개념
| 개념/페이지 | 쉬운 비유 | 개발 역할 및 문법 → 출력 | 구현 기능 |
|---|---|---|---|
| 객체·변수 p4–5 | 이름표가 상자를 가리킴 | `x=[1,2]; x.append(3)` → 같은 리스트의 내용 [1,2,3] | 상태 갱신 |
| 리스트 p7–9 | 순서 있는 사물함 | `a=[8,10,9]; a[1]=11` → [8,11,9] | 시간순 기록 수정 |
| 리스트 메서드 p10–13 | 사물함에 넣고 빼기 | `append`, `insert`, `remove`, `pop`, `sort`, `reverse`, `index`, `count` | 추가·삭제·검색·정렬 |
| 내장함수 p12–13 | 계산기 | `len([2,4])=2`, `sum([2,4])=6`, `min/max=2/4`, `sorted([4,2])=[2,4]` | 요약·원본 보존 |
| 인덱싱·슬라이싱·in p14–16 | 한 칸/여러 칸 꺼내기 | `[8,10,9][-1]` → 9, `[-2:]` → [10,9]; `10 in [8,10]` → True | 최신 기록·포함 검사 |
| 중첩 리스트·CV p17–20 | 바둑판(행×열) | `grid=[[0,30],[50,255]]; grid[1][0]` → 50 | 표, 픽셀 밝기 읽기·수정 |
| 튜플 p21–24 | 고정 규격 카드 | `spec=(12,45); spec[0]` → 12; `(5,)`은 튜플 | 좌표·정원·영상 규격 |
| 언패킹 p25–26 | 묶음을 각각의 칸에 넣음 | `h,w,c=(224,224,3)` → h=224,w=224,c=3 | shape 읽기; 변수 수 일치 |
| 딕셔너리 p27–33 | 항목 이름 붙은 서랍 | `d={'visits':3}; d['visits']=4` → {'visits':4} | 회원 레코드·상태 관리 |
| 중첩 dict·라벨 p33–34 | 서랍 안에 작은 상자 | `d={'log':[3,4]}; d['log'][0]` → 3; `{0:'대기',1:'완료'}[1]` → 완료 | 필드 조회·번호 매핑 |
| 집합 p35–39 | 중복 없는 스티커 모음 | `set(['A','A','B'])` → A,B (순서 미보장) | 고유 식별자·중복 제거 |
| 집합 연산 p37–39 | 벤다이어그램 | `{'A','B'} & {'B','C'}` → B; 합집합 A,B,C; 차집합 A | 공통/미일치 목록 |

| 자료형 | 기호 | 순서 | 중복 | 변경 | 찾기 | 선택 기준 |
|---|---|---|---|---|---|---|
| 리스트 | `[]` | 있음 | 허용 | 가능 | 인덱스 | 순서가 중요하고 변하는 기록 |
| 튜플 | `()` | 있음 | 허용 | 튜플 자체 슬롯 교체 불가 | 인덱스 | 고정 좌표·규격 |
| dict | `{키:값}` | 삽입 순서 보존 | 키 중복 불가, 값 중복 가능 | 가능 | 키 | 속성 이름이 중요한 기록 |
| set | `set()`, `{값,...}` | 의미 있는 순서 없음 | 불가 | 가능 | 포함 여부 | 중복 제거·집합 비교 |
**보충**: 빈 리스트도 가변이다. 리스트 안 요소는 각각 별개 객체일 수 있다. 리스트를 수정할 때 바깥 객체의 id는 유지되지만 요소를 다른 객체로 교체할 수 있다. 빈 dict는 `{}`, 빈 set은 `set()`. 튜플 내부에 가변 리스트를 넣으면 그 리스트 자체는 수정할 수 있다. `id()`는 객체 생존 기간 동안의 식별자이며 모든 실행에서 같은 숫자가 나오지 않는다. 두 이름이 같은 리스트를 가리키면 변경이 공유된다. 재할당은 같은 객체의 내용 수정과 다르며, 불변값의 재할당이 반드시 새 객체를 생성하는 것은 아니다(이미 존재하는 객체 참조 가능).


## 2. 명령어와 영어 뜻
| 명령어/용어 | 영어 원뜻 | 개발 의미와 사용 예 |
|---|---|---|
| object / variable / id | 물체 / 변할 수 있는 것 / identity(객체 정체성) | 데이터 / 데이터가 가리키는 이름 / `id(x)` 객체 식별 |
| mutable / immutable | 바뀔 수 있는 / 바뀌지 않는 | list·dict·set / int·float·str·bool·tuple의 직접 내용 수정 제한 |
| list / tuple | 목록 / 묶음 | `[1,2]` / `(1,2)` |
| dictionary / key / value | 사전 / 열쇠·이름표 / 값 | `d['visits']` |
| set / element | 집합 / 요소 | `set(['A','A'])` |
| append / insert | 덧붙이다 / 끼워 넣다 | `a.append(5)`, `a.insert(0,5)` |
| remove / pop / del | 제거 / 꺼내다 / delete(삭제) | 값 삭제 / 위치(리스트)·키(dict)로 꺼내며 삭제 / `del d['x']` |
| sort / sorted / reverse | 정렬 / 정렬된 / 뒤집다 | 원본 정렬 / 새 리스트 반환 / 기존 순서 역전 |
| index / count / slice | 색인 / 세다 / 조각 | `a.index(5)` / `a.count(5)` / `a[-2:]` |
| len / sum / min / max | length / 합 / minimum / maximum | 개수, 합계, 최솟값, 최댓값 |
| in / get | 안에 / 얻다 | 포함 검사, `d.get('memo','미입력')` |
| update / add | 갱신 / 추가 | `d.update({'x':1})`, `s.add('A')`, `s.update(['B','C'])` |
| keys / values / items | 열쇠들 / 값들 / 항목들 | 딕셔너리의 키/값/(키,값) 뷰 |
| intersection / union / difference | 교차 / 합침 / 차이 | `a&b`, `a|b`, `a-b` 또는 집합 메서드 |
| unpacking / row / column / shape | 포장을 풀다 / 행 / 열 / 모양 | `h,w=(3,4)`, `grid[행][열]` |

## 3. 이전 학습 연결
Git으로 버전 관리 → 변수·print → 숫자/문자열(형 변환, 인덱싱, 포매팅) → 오늘 자료구조(다건 저장·조회·수정·중복 제거·비교) → 반복문/조건문 → CSV/SQL 및 분석 → AI/CV. 오늘 모델 학습이나 영상 인식은 수행하지 않았다.

## 4. 결과물에서 역으로 코드를 찾는 공식
| 만들고 싶은 결과 | 유형 조합 | 코드 공식 |
|---|---|---|
| 최근 2회 출석 | 저장 → 추출 → 출력 | `counts[-2:]` |
| 클래스 운영 리포트 | 저장 → 수정 → 집계 → 표시 | list → 인덱스/append → sum/len → f-string |
| 회원 정보 | 이름표 저장 → 키 조회 → 갱신 | dict → get/update |
| 중복 예약 정리 | 저장 → 변환 → 개수 | list → set → len |
| 예약 대비 출석 대조 | 저장 → 중복 제거 → 비교 → 정렬·출력 | set → & / - → sorted |
| 운동 영상 기초 | 표 저장 → 행·열 조회 → 값 수정 → 규격 | nested list → [y][x] → tuple |
| 코드 읽기 | 자료형 확인 → 접근 방식 → 변경/반환 구분 → 결과 예상 | type, index/key, sort/sorted, print |


## 5. 가상 응용 실습
모든 코드는 가상 회원 및 수업 자료만 사용한다. id()는 객체 동일성 보충 설명용. 집합 출력은 sorted로 정렬해 비교한다.

### 1. 객체와 리스트: 기록 추가·수정·집계
[AI 응용 예시] 독립 실행 가능한 가상 데이터 코드.
```python
# 가상 클래스별 참여 인원(명), 동일 정원 12명
counts = [8, 10, 9]
before = id(counts)
counts[1] = 11
counts.append(12)
print("참여 인원:", counts)
print("동일 리스트 객체:", before == id(counts))
print("최근 2회:", counts[-2:])
print("회차 수:", len(counts))
print("총 참가 횟수:", sum(counts))
print("평균 정원 사용률:", f"{sum(counts)/(len(counts)*12):.1%}")
print("최소/최대:", min(counts), max(counts))
print("정렬본:", sorted(counts))
print("원래 기록:", counts)
```
[AI 실행 검증] 실제 Python 3.12.16 로컬 출력:
```text
참여 인원: [8, 11, 9, 12]
동일 리스트 객체: True
최근 2회: [9, 12]
회차 수: 4
총 참가 횟수: 40
평균 정원 사용률: 83.3%
최소/최대: 8 12
정렬본: [8, 9, 11, 12]
원래 기록: [8, 11, 9, 12]
```

### 2. 튜플·중첩 리스트: 표와 고정 규격
[AI 응용 예시] 독립 실행 가능한 가상 데이터 코드.
```python
# 각 행은 가상 수업 한 회; 열은 참여 인원, 진행 시간(분)
sessions = [[8, 40], [11, 50], [9, 45]]
sessions[0][1] = 45
sessions[1][0] = 10
print("수업표:", sessions)
print("두 번째 회차 참여:", sessions[1][0])
print("표 크기:", len(sessions), len(sessions[0]))
class_spec = (12, 45)
capacity, planned_minutes = class_spec
print("계획 정원/시간:", capacity, planned_minutes)
# 가상의 8비트 픽셀 표, 카메라 영상이 아님
pixels = [[0, 30, 0], [30, 120, 30], [0, 30, 0]]
pixels[1][1] = 255
shape = (len(pixels), len(pixels[0]))
print("픽셀 중심/크기:", pixels[1][1], shape)
```
[AI 실행 검증] 실제 Python 3.12.16 로컬 출력:
```text
수업표: [[8, 45], [10, 50], [9, 45]]
두 번째 회차 참여: 10
표 크기: 3 2
계획 정원/시간: 12 45
픽셀 중심/크기: 255 (3, 3)
```

### 3. 딕셔너리: 가상 회원 레코드
[AI 응용 예시] 독립 실행 가능한 가상 데이터 코드.
```python
member = {"code": "DEMO-A", "tickets": 10, "visits": 3,
          "minutes": [40, 45, 50]}
member["visits"] = 4
member["minutes"].append(45)
member.update({"class": "워킹", "status": "등록"})
print("회원 코드:", member["code"])
print("남은 수강권:", member["tickets"] - member["visits"])
print("누적 운동 시간(분):", sum(member["minutes"]))
print("선택 메모:", member.get("memo", "미입력"))
print("키 목록:", list(member.keys()))
print("상태 코드 예시:", {0: "미예약", 1: "예약", 2: "출석"}[2])
```
[AI 실행 검증] 실제 Python 3.12.16 로컬 출력:
```text
회원 코드: DEMO-A
남은 수강권: 6
누적 운동 시간(분): 180
선택 메모: 미입력
키 목록: ['code', 'tickets', 'visits', 'minutes', 'class', 'status']
상태 코드 예시: 출석
```

### 4. 집합: 중복 제거·예약/출석 비교
[AI 응용 예시] 독립 실행 가능한 가상 데이터 코드.
```python
# 모두 가상 코드, 단일 회차의 예약과 출석; 별도 결석 사유는 알 수 없음
booking_log = ["DEMO-A", "DEMO-B", "DEMO-C", "DEMO-C", "DEMO-D"]
booked = set(booking_log)
attended = {"DEMO-A", "DEMO-C", "DEMO-E"}
print("예약 원본 건수:", len(booking_log))
print("고유 예약 인원:", len(booked))
print("예약 및 출석:", sorted(booked & attended))
print("예약 기록만:", sorted(booked - attended))
print("출석 기록만:", sorted(attended - booked))
print("전체 고유 코드:", sorted(booked | attended))
print("예약자 중 출석 기록 비율:", f"{len(booked & attended)/len(booked):.1%}")
```
[AI 실행 검증] 실제 Python 3.12.16 로컬 출력:
```text
예약 원본 건수: 5
고유 예약 인원: 4
예약 및 출석: ['DEMO-A', 'DEMO-C']
예약 기록만: ['DEMO-B', 'DEMO-D']
출석 기록만: ['DEMO-E']
전체 고유 코드: ['DEMO-A', 'DEMO-B', 'DEMO-C', 'DEMO-D', 'DEMO-E']
예약자 중 출석 기록 비율: 50.0%
```

## 6. 오류 유형과 해결
사용자 실제 오류가 아니라 AI가 새 예제로 재현한 오류. 교재 오류와 구분한다.
| 재현 코드 | 실제 오류 메시지 | 수정 예 → 출력 |
|---|---|---|
| `a=[1,2]; a[2]` | `IndexError: list index out of range` | `a=[1,2]; print(a[-1])` → `2` |
| `a=(1,2); a[0]=3` | `TypeError: 'tuple' object does not support item assignment` | `a=(1,2); a=(3,2); print(a)` → `(3, 2)` |
| `d={'code':'A'}; d['memo']` | `KeyError: 'memo'` | `d={'code':'A'}; print(d.get('memo','미입력'))` → `미입력` |
| `s={'A','B'}; s[0]` | `TypeError: 'set' object is not subscriptable` | `s={'A','B'}; print(sorted(s)[0])` → `A` |
| `a,b=(1,2,3)` | `ValueError: too many values to unpack (expected 2)` | `a,b=(1,2); print(a,b)` → `1 2` |
| `a=[1,2]; a.remove(9)` | `ValueError: list.remove(x): x not in list` | `a=[1,2]; print(9 in a)` → `False` |
| `s={'A'}; s.remove('B')` | `KeyError: 'B'` | `s={'A'}; print('B' in s)` → `False` |

TypeError=자료형/지원하지 않는 동작, IndexError=위치 범위, KeyError=없는 키/집합 요소, ValueError=값·개수 문제. 디버깅 순서: 오류 이름 → 마지막 문제 줄 → type/len/키·요소 확인 → 최소 수정 → 같은 입력 재실행. sort()는 원본 변경 후 None을 반환하므로 결과를 별도 저장하려면 sorted() 사용.

## 7. 복습
- 한 회차 값을 바꿀 때 인덱스, 여러 값을 연속 범위로 바꿀 때 슬라이싱 대입(보충) 또는 각각의 인덱스 대입.
- 회원 속성은 이름이 중요하므로 dict, 출석 비교는 set, 표는 중첩 리스트.
- 빈 자료 및 분모 0의 검사는 조건문·예외처리 단계에서 추가. 실제 회원/환자 데이터는 사용하지 않는다.
