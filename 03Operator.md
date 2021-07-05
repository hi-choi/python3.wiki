
Operator
=======================
Document
---
### **산술 연산자**
* 덧셈
  * 정수형, 실수형
    * 정수 + 정수 = 정수
    * 실수 + 실수 = 실수
    * 정수 + 실수 = 실수
  * 문자형
    * 문자열의 연결
  * '숫자 + 문자열' 형태의 덧셈은 불가능
* 뺄셈
  * 정수형, 실수형만 가능
* 곱셈
  * 문자형에서의 곱셈은 문자형의 반복을 의미
<pre><code>str1 = 'Hello, World!!'
str1 *3</code></pre>
* 나눗셈
  * 몫
    * '/'와 '//'을 사용
    * '/'의 경우 소수점을 포함한 값을 리턴
    * '//'의 경우 소수점을 제외한 정수값만을 리턴
<pre><code>10 /3 # 소수점 포함
10//3 # 소수점 제외 정수만</code></pre>
  * 나머지
    * '%'를 사용
<pre><code># ex6 - 빵 나누어 주기
bread = int(input('빵이 몇개 있는지 입력해주세요.'))
diver = int(input('나누어줄 빵의 갯수를 입력해주세요.'))

stud = bread // diver
divmod = bread % diver

print(f'{bread}개의 빵은 {diver}개 씩, {stud}명의 학생에 나눠줄 수 있고,')
print(f'{divmod}개의 빵이 남음')</code></pre>

* 거듭제곱
  * '**'를 사용
<pre><code># ex7 - 전염병 감염자 수 구하기
day = int(input('몇일 후의 감염자를 계산할지 입력하세요.'))
num = 2 ** day
print(f'{day}일 후 감염자 수는 {num}명 입니다.')</code></pre>

### **할당 연산자**
* 종류 : '=, +=, -=, *=, /=, %=, //=, **='

### **비교 연산자**
* 종류 : '==, !=, >, >=, <, <='

### **논리 연산자**
* 종류 : 'and, or, not'

<pre><code># ex9 - 범버카 탑승 가능 여부
height = int(input('어린이의 신장을 입력해주세요.'))
isRide = height >= 120
print(f'탑승 가능여부 : {isRide} (True : 탑승가능)')

# ex10 - 범버카 탑승 가능 여부2
height = int(input('어린이의 신장을 입력해주세요.'))
isRide = height >=120 and height < 170
print(f'탑승 가능여부 : {isRide} (True : 탑승가능)')</code></pre>


### **조건식**
* 단항 연산자 : 피연산자 한 개 사용 ex) not
* 이항 연산자 : 피연산자 두 개 사용 ex) 산술 연산자, 할당 연산자, 비교 연산자, 논리 연산자(not 제외)
* 삼항 연산자 : 피연산자 세 개 사용 (조건식)

### **삼항연산자**
* 형태 : x **if** 조건식 **else** y
<pre><code># ex11 - 적자/흑자 판단하기
inmoney = int(input('수입을 입력해주세요.'))
outmoney = int(input('지출을 입력해주세요.'))
result = '흑자' if inmoney >= outmoney else '적자'
print(f'수입 : {inmoney}')
print(f'지출 : {outmoney}')
print(result)</pre></code>

<pre><code># ex12 - 윤년
year = int(input('년도를 입력해주세요.'))
isYun = '윤년입니다.' if year % 4 == 0 and year%100 != 0 or year % 400 == 0 else '윤년이 아닙니다.'
print(isYun)</code></pre>

### **Operator Module**
* import operator as op
* 산술 연산
<pre><code>op.add(10, 20) # 덧셈
op.sub(10, 20) # 뺄셈
op.mul(10, 20) # 곱셈
op.floordiv(10, 3) # 정수 몫 : //
op.truediv(10, 3) # 실수 몫 : /
op.mod(10, 3) # 나머지
op.pow(2, 30) # 지수</code></pre>

* 비교 연산
<pre><code>op.eq(10, 20)
op.ne(10, 20)
op.gt(10, 20)
op.lt(10, 20)
op.ge(10, 20)
op.le(10, 20)</code></pre>

* 논리 연산
<pre><code>x = op.eq(10, 20)
y = op.lt(10, 20)
op.and_(x, y)
op.or_(x, y)</code></pre>

---------------------------
Code
----
python : [02operator](https://github.com/hi-choi/python3/blob/master/02operator.py)

Note
----

[Previous Document](https://github.com/hi-choi/python3/wiki)