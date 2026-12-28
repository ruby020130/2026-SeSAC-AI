# Python 프로그래밍 및 데이터 처리 기초

## Day 05. Python 조건문

### 오늘 배운 내용

파이썬 자료형과 제어문

### 핵심 개념

Boolean 자료형: True와 Flase 두 가지 깂만 가지며 첫글자는 반드시 대문자임
비교 연산자
- == 같다  / != 다르다  /  > 크다  /  < 작다  /  >= 크거나 같다  /  <= 작거나 같다
논리 연산자
- A and B : 그리고 : A와 B가 둘 다 참일 때
- A or B : 또는 : A와 B 중 하나라도 참일 때
- not A : 아니다 : A가 거짓일 때
True는 1, False는 0처럼 계산되며 기준 몇개가 만족하는 지 셀 때 유용
자료형의 참과 거짓
- Truthy: 조건문에서 참으로 평가되는 값
    Falsy를 제외한 모든 값: 1, "abc", [0] 등
- Falsy: 조건문에서 거짓으로 평가되는 값
    0, 0.0  /  ""(빈 문자열)  /  [],(),{},set() (빈자료형)  /  None
객체 복사
- 불변 객체: 별도의 복사가 필요없음
- 가변객체
    리스트를 다른 변수에 ' = ' 넣으면 복사 안됨/ 같은 리스트에 하나 더 붙음
    원본도 변형되기때문에 복사를 해야함
    백업본을 만들면 새 리스트에서 변형되고 원본은 유지함
    얕은 복사[copy.()]: 바깥 그릇만 새로 만들고, 그 안에 든 값은 원본과 함께 사용
    깊은 복사[copy.deepcopy()]: 안에까지 딕셔너리가되며 리스트를 모두 새로 만듦
        여러겹으로 된 데이터의 원본을 지키면서 복사본 고쳐야하는 경우에 사용
    deepcopy()를 해야 완전한 분리가 가능함

제어문
상황에 따라 실행할 코드를 고르거나 같은 일을 반복하게 만드는 것
if, while, for이 있음
<if>
기본 구조
- if 조건:
(4칸까 들여쓰기)조건이 참일 때 실행할 코드
- 조건이 False면 들여쓴 if 블록 전체를 건너뜀
규칙
- if 뒤에 조건 사용
- 줄 끝에 콜론 : 을 붙임
- 조건이 참일 경우 실행할 코드는 스페이스 4칸 들여쓰기를 함
- 들여쓰지 않는 코드는 if와 상관없는 코드
- else: 조건이 맞을 때만 바꾸기/ "아니면"의 결과
- elif
    갈래가 3개 이상이면 사용
    범위를 다 쓰지 않아도 됨
        = 여기까지 내려왔다는 것은 위의 조건이 모두 False였다는 뜻이기 때문
    조건의 순서가 결과를 바꿈
    코드 짤 때는 높은 것 부터 낮은 순서로 짜기
여러개를 하면 각각 따로 검사해서 결과가 모두 출력 되어버림
elif를 사용하면 하나만 선택해서 출력
조건마다 따로 확인 해야될 경우에는 각 if 사용 하나만 골라야하는 경우 elif
중접if
if 안에 if 넣기 가능, 들여쓰기가 한 단계 더 깊어짐
특정 조건이 참일 때, 그 안에 추가 조건을 확인할 때 사용
중첩이 깊어지면 읽기 어렵기 때문에 and로 합치기
아예 리스트로 묶어서 in을 사용해서 확인하기
and만 쓰는 경우 두 조건이 모두 참인 경우만 처리, 
나머지 경우에도 결과가 필요한 경우 elif, else 이어 붙이거나 중첩 if 사용
한줄if
기준값을 바꾸면 결과가 달라짐
어디서부터 "의심"으로 볼지 조건문의 기준 값이 정해짐

### 실습 내용

True와 False는 1, 0 처럼 계산
print(int(True))  # 1
print(int(True))  # 0
print(sum[True, False, True, True])  # 3

가변 객체 복사하기
origin = ["A", "B", "C"]
backup = origin.copy()
backup.append("D")
print(original)  # 원본 안전
print(backup)    # 변형된 복사본

if문 자주 하는 실수 모음,
1. if temp >= 38.0  # ':' 콜론 빠뜨림
    print("발열")
2. if temp >= 38.0  
print("발열")  # 들여쓰기x
3. if temp >= 38.0  
    print("발열")
        ptint("해열제")  # 들여쓰기 칸 수가 다름
4. if temp == 38.0  # 비교는 등호 두개 ==  
    print("38도)

elif는 범위를 다 사용하지 않아도 됨
1. if glucose >= 126:
    result = "당뇨병 의심"
   elif 100 <= glucose < 126:
    reuslt = "공복혈당장애"
   else:
    reuslt = "정상"
2. if glucose >= 126:
    result = "당뇨병 의심"
   elif glucose >= 100:
    reuslt = "공복혈당장애"
   else:
    reuslt = "정상"
=> 1, 2번의 두번째 elif는 결국 결과가 같음

논리 연산자로 조건 조합
if age >= 65 or has_diabetes"
    print("독감 예방접종 권고")
if not fasting:
    print("공복이 아님 -> 혈장 재검")

중첩 if
if temp >= 38.0:
    if age_month < 3:
        action = "생후 3개월 미만 발열 -> 응급"
    else:
        action = "해열제 투여 후 경과 관찰"
else:
    action = "정상 체온"
print(action)

and로 합치기
if temp >= 38.0 and age_months < 3:
    action = "즉시 응급 평가"

in 활용 조건
red_flags = ["흉통", "호흡곤란", "의식저하", "편측마비"]
complaint = "흉통"

if complaint in ed_flags:
    triage = "긴급"
else:
    triage = "일반"
print(triage)

in not 활용 조건
measured_items = {"체온", "혈압"}
item = "맥박"
if item not in measured_items:
    print(f"{item} 측정이 필요합니다.")

자주하는 실수
complaint = "복통"
<if complaint == "흉통" or "호흡곤란":
    print("긴급")>
1. complaint == "흉통" or complaint == "호흡곤란":
    print("긴급")
2. complaint in ["흉통, "호흡곤란"]:
    print("긴급")

한 줄if
값1 if 조건 else 값2
status = "발열" if temp >= 38.0 else "정상"

### 새롭게 알게 된 점

if문은 익숙했었는데, 한 줄로 줄여서 코드를 짤 수 있다는 점
기준 값에서 따라 판정이 달라져 낮추면 환자는 줄지만, 의심으로 판정이 되는 경우가 늘어나는 것처럼
결과 값이 많이 달라진다는 것

### 어려웠던 점

in not 등 논리 연산자 같이 조건이 많아지면 아직 헷갈림


### 추가로 공부할 내용

제어문 복습 및 저번주 내용 복습하기
코드짜고 결과값이 어떻게 나올지 한 번 더 생각하기
