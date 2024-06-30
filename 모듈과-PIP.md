## 파이썬 모듈과 패키지 강의 

### 목차 

1. 모듈의 개념과 사용법

2. 표준 라이브러리 소개

3. 패키지 설치 및 사용 (pip 사용법)


---


### 1. 모듈의 개념과 사용법 

#### 설명 

모듈은 파이썬 코드가 들어 있는 파일입니다. 모듈은 다른 파이썬 파일에서 재사용할 수 있는 함수, 클래스, 변수 등을 포함할 수 있습니다. 모듈을 사용하면 코드의 재사용성을 높이고, 코드의 가독성을 개선하며, 대규모 프로젝트를 체계적으로 관리할 수 있습니다.
모듈을 사용하려면 `import` 키워드를 사용하여 모듈을 불러옵니다.
#### 예시 
 
1. **모듈 만들기** : `my_module.py` 파일을 생성하고 다음 코드를 작성합니다.

```python
# my_module.py
def greet(name):
    return f"Hello, {name}!"

def add(a, b):
    return a + b
```
 
2. **모듈 사용하기** : 다른 파이썬 파일에서 모듈을 불러와 사용합니다.

```python
# main.py
import my_module

result = my_module.greet("Alice")
print(result)  # Hello, Alice!

sum_result = my_module.add(3, 5)
print(sum_result)  # 8
```

#### 연습문제 
 
1. `math_operations.py`라는 모듈을 만들고, 두 숫자의 곱을 반환하는 `multiply` 함수와 두 숫자의 나눗셈을 반환하는 `divide` 함수를 정의하세요. 그런 다음 이 모듈을 불러와서 사용하세요.

```python
# math_operations.py
def multiply(a, b):
    return a * b

def divide(a, b):
    return a / b
```


```python
# main.py
import math_operations

print(math_operations.multiply(6, 4))  # 24
print(math_operations.divide(20, 5))  # 4.0
```


---


### 2. 표준 라이브러리 소개 

#### 설명 

파이썬 표준 라이브러리는 파이썬 설치 시 함께 제공되는 모듈과 패키지의 모음입니다. 표준 라이브러리는 다양한 기능을 제공하며, 추가 설치 없이 바로 사용할 수 있습니다.

#### 주요 모듈 소개 
 
1. **`math` 모듈** : 수학 함수와 상수를 제공합니다.

```python
import math

print(math.sqrt(16))  # 4.0
print(math.pi)  # 3.141592653589793
```
 
2. **`datetime` 모듈** : 날짜와 시간 처리를 위한 기능을 제공합니다.

```python
import datetime

now = datetime.datetime.now()
print(now)  # 현재 날짜와 시간 출력

today = datetime.date.today()
print(today)  # 현재 날짜 출력
```
 
3. **`random` 모듈** : 난수 생성 및 랜덤 관련 기능을 제공합니다.

```python
import random

print(random.randint(1, 10))  # 1부터 10 사이의 랜덤 정수 출력
print(random.choice(['apple', 'banana', 'cherry']))  # 리스트에서 랜덤 선택
```

#### 연습문제 
 
1. `math` 모듈을 사용하여 세 개의 숫자 리스트에서 각 숫자의 제곱근을 구하고 출력하세요.

```python
import math

numbers = [4, 9, 16, 25]
square_roots = [math.sqrt(num) for num in numbers]
print(square_roots)  # [2.0, 3.0, 4.0, 5.0]
```
 
2. `datetime` 모듈을 사용하여 현재 날짜와 시간을 각각 출력하고, 7일 후의 날짜를 계산하여 출력하세요.

```python
import datetime

now = datetime.datetime.now()
print(f"현재 시간: {now}")

today = datetime.date.today()
print(f"현재 날짜: {today}")

future_date = today + datetime.timedelta(days=7)
print(f"7일 후 날짜: {future_date}")
```
 
3. `random` 모듈을 사용하여 1에서 100 사이의 숫자 중 랜덤하게 5개를 선택하여 리스트로 출력하세요.

```python
import random

random_numbers = random.sample(range(1, 101), 5)
print(random_numbers)
```


---


### 3. 패키지 설치 및 사용 (pip 사용법) 

#### 설명 
패키지는 모듈의 모음으로, 큰 규모의 프로젝트를 체계적으로 관리하기 위해 사용됩니다. 외부 패키지는 `pip` 명령어를 사용하여 설치할 수 있습니다. `pip`는 파이썬 패키지 관리 시스템으로, 다양한 서드파티 패키지를 쉽게 설치하고 관리할 수 있습니다.
#### pip 사용법 
 
1. **패키지 설치** : `pip install 패키지명` 명령어를 사용하여 패키지를 설치합니다.

```sh
pip install requests
```
 
2. **패키지 사용** : 설치된 패키지를 임포트하여 사용할 수 있습니다.

```python
import requests

response = requests.get('https://api.github.com')
print(response.status_code)  # 200
```
 
3. **패키지 목록 확인** : `pip list` 명령어를 사용하여 설치된 패키지 목록을 확인합니다.

```sh
pip list
```
 
4. **패키지 제거** : `pip uninstall 패키지명` 명령어를 사용하여 패키지를 제거합니다.

```sh
pip uninstall requests
```

#### 연습문제 
 
1. `requests` 패키지를 설치하고, 해당 패키지를 사용하여 [https://api.github.com](https://api.github.com/)  에 GET 요청을 보내고, 응답 상태 코드를 출력하세요.

```sh
pip install requests
```

