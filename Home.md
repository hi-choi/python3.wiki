# **Prologue**
## 1. python 개발환경 구축
* Please refer to the [link]() for details.

***
# **Python Basic**
## 1. 변수
* 형식 : 변수명 = 초기화할 값
* 변수 이름 규칙
  * 영문자를 사용할 것
  * 첫글자는 소문자를 사용할 것
  * 두 개 이상의 단어가 조합된 경우 낙타표기법을 따름 ex) newItem
  * 예약어는 사용할 수 없음
  * '_'를 제외한 특수문자를 사용할 수 없음
  * 숫자는 첫글자에는 사용할 수 없음

* 자료형
  * 정수형(Integer)
    * 소수점이 없는 숫자 데이터
    * Java와 달리 저장할 수 있는 숫자 크기의 제약이 적음
<pre><code>bigint = 12345678901234567890123456789012345678901234567890
print(bigint)</code></pre>

  * 실수형(float)
    * 소수점이 있는 숫자 데이터
    * 메모리 제약으로 소수점 16번째 자리까지만 저장되고 나머지는 손실됨
<pre><code>bigfloat = 1.12345678901234567890
print(bigfloat)</code></pre>

  * 문자형(string)
    * 파이썬은 문자형과 문자열형을 모두 문자형으로 간주함
    * 작은따옴표('')를 이용해 변수에 값 저장
<pre><code>nickname = 'Ms.Song'
print(nickname)</code></pre>

  * 논리형(bool)
    * 참 : True
    * 거짓 : False
<pre><code>myName = True
myName = False</code></pre>

* type함수
  * 변수에 저장된 데이터가 어떤 자료형인지 알기 위해 사용
<pre><code>print(type(123))
print(type('123'))
print(type(True))
</code></pre>

* bool함수
  * 논리값 확인을 위해 사용
<pre><code>bool(True)
bool(1)
</code></pre>

* 다중 선언
  * python에서만 가능
<pre><code>x=y=z=10
</code></pre>

* Please refer to the [link](01Varaible) for details.
* Example File : [01basic](https://github.com/hi-choi/python3/blob/master/01basic.py)

## 2. I/O
* 출력
  * print함수 사용
  * 자릿수 구분
<pre><code>million1 = 1000000
million2 = 1_000_000</code></pre>

* 입력
  * input함수 사용
<span><code>name= input('이름을 입력하세요 ')</code></span>
  * input으로 입력받을 경우 항상 문자형으로 입력받아지므로 정수형, 실수형 데이터가 필요할 때는 형변환 작업이 필요하다.
<pre><code>one = int(input('정수를 입력해주세요.'))
two = float(input('실수를 입력해주세요.'))</code></pre>

* 자료형 변환
  * str() : 문자형으로 변환
<pre><code>str(123)</code></pre>
  * int() : 정수형으로 변환
<pre><code>int('123')</code></pre> 
  * float() : 실수형으로 변환
<pre><code>float(123)</code></pre>
* 여러개 값 출력하기
  * '+' 사용
<pre><code>print('To.' + email)
print('▶ 아이디 및 비밀번호 확인')
print(' '+ name +' 고객님 안녕하세요.')
print(' '+ name +' 고객님의 아이디와 비밀번호는 아래와 같습니다.')
print(' 아이디 : '+ userid)
print(' 비밀번호 : '+ passwd)</code></pre>
  * ',' 사용 : +와 유사하나 공백이 하나 더 추가되어 출력된다.
 <pre><code>print('To.' , email)
print('▶ 아이디 및 비밀번호 확인')
print(' ', name ,' 고객님 안녕하세요.')
print(' ', name ,' 고객님의 아이디와 비밀번호는 아래와 같습니다.')
print(' 아이디 : ', userid)
print(' 비밀번호 : ', passwd)</code></pre>
  * format함수 사용
    * 문자열 템플릿으로 출력(python3 지원 기능)
 <pre><code>print('To. {0}'.format(email))
print('▶ 아이디 및 비밀번호 확인')
print('  {0}고객님 안녕하세요.'.format(name))
print('  {0}고객님의 아이디와 비밀번호는 아래와 같습니다.'.format(name))
print(' 아이디 : {0}'.format(userid))
print(' 비밀번호 : {0}'.format(passwd))</code></pre>
  * formata문자열 사용
    * python2 지원 기능
<pre><code>print('To. %s' % email)
print('▶ 아이디 및 비밀번호 확인')
print('  %s고객님 안녕하세요.' % name)
print('  %s고객님의 아이디와 비밀번호는 아래와 같습니다.' % name)
print(' 아이디 : %s' % userid)
print(' 비밀번호 : %s' % passwd)</code></pre>

  * f-string사용 (py 3.6부터 지원)
 <pre><code>print(f'To. {email}')
print(f'▶ 아이디 및 비밀번호 확인')
print(f'  {name}고객님 안녕하세요.')
print(f'  {name}고객님의 아이디와 비밀번호는 아래와 같습니다.')
print(f' 아이디 : {userid}')
print(f' 비밀번호 : {passwd}')</code></pre>

* Please refer to the [link](02IO) for details.
* Example File : [01basic](https://github.com/hi-choi/python3/blob/master/01basic.py)
* Example File : [ex02](https://github.com/hi-choi/python3/blob/master/ex02.py)
* Example File : [02operator](https://github.com/hi-choi/python3/blob/master/02operator.py)

## 3. 연산자
* Please refer to the [link]() for details.
* Example File : [02operator](https://github.com/hi-choi/python3/blob/master/02operator.py)


***
# **Python Intermediate**


***
# **Python Advanced**
