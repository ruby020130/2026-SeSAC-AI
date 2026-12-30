# Python 프로그래밍 및 데이터 처리 기초

## Day 07. Python 함수

### 오늘 배운 내용

파이썬 함수 이론 및 실습

### 핵심 개념

함수란? 
자주 쓰는 코드를 하나로 묶어 이름을 붙인 것
정의
- def: 함수 만들때 앞에 무조건 있어야됨
- 함수이름: 뭘로 작성해도 상관은 없지만, 어떤일을 하는 지 알 수 있도록 동사를 사용하는 것이 좋음
- (매개변수): 뒤에 꼭 ":"을 사용해야함
- 들여 쓰기 후 실행할 코드 작성하기: 함수안에 소속된다는 의미
- return을 쓰고 결과값 입력하기
구조
- def 함수이름(매개변수):
    실행할 코드
    return 결과
함수를 만들고 호출을 해야 실행이 가능함
실행할 때 ()를 붙여야 실행 가능
pass
- 뭘 할지 모를 때 일단 아무것도 하지 않음으로 자리를 채우는 게 가능
- 실행할 코드 위치에 작성하지만, 들여쓰기 블록이 필요한 곳이면 어디서나 가능
- 에러 없이 실행이 가능하고 아무일도 일어나지 않음
매개변수: 함수를 만들때 괄호안에 쓰느 변수이름
인수: 함수를 부를 때 넣는 실제값
매개 변수가 작성된 순서대로 전달됨, 순서대로 안하면 의미가 아예 달라짐
return: 함수에서 계산한 결과를 함수를 호출한 곳으로 돌려주는 명령어
**print와 return의 차이**
print: 화면으로 한 번 꺼내주는 것이고 변수에 저장되거나 다른 계산에는 사용이 불가능
return: 결과를 함수 밖으로 반환해줌
여러값을 한 번에 돌려주는 것은 return 값을 쉼표로 쓰면 튜플로 돌려줌.
키워드인수: 매개변수 이름을 적어서 넣으면 순서 헷갈림x
여러개의 인수 받기 : *
인수를 딕셔너리로 받기 : **
타입힌트: 매개변수와 반환값이 어떤 타입인지 적어 두는 표시
- 자주 쓰는 타입: int, float, str, bool, list[int], dict[str. float], tuple[int, int], None
구조
- def 함수이름(매개변수: 타입, 매개변수: 타입) -> 반환타입:
	...
설명일 뿐이고 강제하지는 않음
자동완성 및 미리경고, 에러없이 실행에 도움
설명서를 읽을 수 있음
Docstring
"""설명""" 함수 바로 아래에 사용하면 함수 설명사가 됨 help(함수이름)으로 볼 수 있음
나중에 만든 함수 확인할 때 확인하기 쉬움
단위나 사용조건을 잘 적어두면 입력 오류를 방지할 수 있음
LEGB규칙
- L(지역변수): 지금 실행 중인 함수 안
- E(감싸는 함수): 함수 안에 함수가 있을 때, 바깥쪽 함수 안
- G(전역): 맨 바깥 (코드셀의 맨 바깥이라고 생각해도됨! 들여쓰기가 없는 게 예시!)
- B(내장): 파이썬이 미리 만들어 둔 이름
지역 변수는 밖에서 사용x
- 바깥에서 안에 있는 함수 못찾음 
/ 전역 변수안 안에서 읽기 가능

lambda
: def 없이 한 줄로 만드는 간단한 함수
return을 사용하지 않음
정렬 기준을 정할 때 많이 사용
- sorted(목록, key=함수) - key 함수가 돌려주는 값을 기준으로 정렬 작은수-> 큰수 정렬
map(함수, 목록): 모든 값에 함수를 적용
filter(함수, 목록): 함수 조건에 맞는 값만 골라내기

### 실습 내용

함수 정의 및 호출
def greet():
    print("Hi, My name is HONGGILLDONG.")
greet()
----------------------------------------------------------------------------------
pass
def greet():
    pass
greet()
----------------------------------------------------------------------------------
매개변수와 인수
def greet_patient(name):
    print(f"{name}님, 진료실로 들어오세요.")
greet_patient("김철수")

여러개의 매개변수
def show_info(name, age):
    print(f{name}, {age}세")
show_info("철수", 20)
-----------------------------------------------------------------------------------
함수 결과 돌려주기
def add(a, b):
    return a + b
result = add(3, 5)
print(result)
------------------------------------------------------------------------------------
여러 값을 한 번에 돌려주기
def min_max(values):
    return min(values), max(values)
low, high = min_max([160, 153, 178, 143, 182])
print(low, high)
-------------------------------------------------------------------------------------
매개변수에 기본값 지정하기
def greet(name, message="안녕하세요"):
    print(f"{message}, {name}님!")
greet("철수")
greet("영희","반갑습니다")
--------------------------------------------------------------------------------------
키워드 인수
def calculate_bmi(weight, height):
    return weight / height ** 2
calculate_bmi(70, 1.75)
calculate_bmi(weight=70, height=1.75)
calculate_bmi(height=1.75, weight=70)
---------------------------------------------------------------------------------------
여러 개의 인수 받기
def average(*values):
    print(values)
    return sum(values) / len(values)
avg = average(120, 125, 130, 128)
print(avg)
---------------------------------------------------------------------------------------
인수를 딕셔너리로 받기
def make_record(patient_id, **info):
    record = {"id": patient_id}
    for key, value in info.items():
        record[key] = value
    return record
r = make_record("P001", age=45, sex="M", allergy="penicillin")
print(r)
----------------------------------------------------------------------------------------
타입힌트
def calculate_bmi(weight: float, height: float) -> float
    return weight / height ** 2
def greet_patient(name: str) -> str:
    return f"{name}님, 진료실로 들어오세요."
----------------------------------------------------------------------------------------
Docstring
def calculate_bmi(weight, height):
    """체질량지수(BMI)를 계산한다.

    weight: 체중 (kg)
    height: 키 (m) <- cm가 아님에 주의!
    반환: BMI (kg/m^2)
    """
    return weight / height ** 2
help(calculte_bmi)
-----------------------------------------------------------------------------------------
lambda
def square(x):
    return x ** 2
square = lambda x: x ** 2
print(square(5))

매개변수가 여러 개인 경우
add = lambda a, b: a + b
multiply = lambda a, b: a * b
print(add(3, 5))
print(multiply(3, 5))

정렬 기준정하기
patients = [
    {"name": "김철수", "age": 67},
    {"name": "이영희", "age": 34},
    {"name": "박민수", "age": 52}
]
by_age = sorted(patients, key=lambda p: p["age"])
print(by_age)

최댓값, 최솟값 기준 정하기
younget = min(patients, key=lambda p: p["age"])
print(youngest)
print(youngest["name"])
------------------------------------------------------------------------------------------
map(함수, 목록)
numbers = [1, 2, 3, 4, 5, 6]
result = list(map(lambda n: n * 1, numbers))
print(result)

filter(함수, 목록)
numbers = [1, 2, 3, 4, 5, 6]
result = list(filter(lambda n: n % 2 == 0, numbers))
print(result)

### 새롭게 알게 된 점

전반적으로 다
새롭고 어려운 내용이 한가득이었다

### 어려웠던 점

pass까지 이해하고 나머지는 전부 어려웠다.

### 추가로 공부할 내용

내장 변수 다시 복습하고 개인적으로 테스트하기
