
조건문
=======================
Document
---
### **if문**
<pre><code>if 조건식 : 
    실행문
elif 조건식 : 
    실행문
elif 조건식 : 
    실행문
else : 
    실행문</code></pre>
<pre><code># ex) 국가재난지원금
count = int(input('인원수를 입력하세요'))
if count == 1 : money = 400_000
elif count == 2 : money = 600_000
elif count == 3 : money = 800_000
else : money = 1_000_000
print(f'{money:,.1f}원 지원')</code></pre>

### **pass**
  * 조건문을 코딩할 때 실행문이 아직 정해지지 않은 경우 사용
<pre><code> if (score >= 80):
     pass
 else :
     pass</code></pre>

### **중첩if문**
* 조건문 내에 또 다른 조건문을 사용한 조건문
<pre><code># ex) 마스크 구매가능 요일 출력
year = int(input('출생 연도 끝자리 입력 : '))
age = int(input('만 나이 입력:'))
if age <65 :
    if year == 1 or year == 6 : print('월요일 구매 가능합니다.')
    elif year == 2 or year == 7 : print('화요일 구매 가능합니다.')
    elif year == 3 or year == 8 : print('수요일 구매 가능합니다.')
    elif year == 4 or year == 9 : print('목요일 구매 가능합니다.')
    else: print('금요일 구매 가능합니다.')
else :
    print('언제든지 구매 가능합니다.')</code></pre>

### **switch문**
* python에는 switch문이 존재하지 않는다.
---------------------------
Code
----
python : [03if](https://github.com/hi-choi/python3/blob/master/03if.py)<br>
python : [ex08](https://github.com/hi-choi/python3/blob/master/ex08.py)

Note
----

[Previous Document](https://github.com/hi-choi/python3/wiki)