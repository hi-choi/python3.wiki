
반복문
=======================
Document
---
### **for문**
* 지정된 횟수만큼 반복
<pre><code></code> for 변수 in range (초기값,끝값,크기): 
    실행문</pre>
<pre><code># 1~10까지 정수 출력
for i in range(1, 10+1):
    print(i)

# 2~10 사이 짝수 출력
for i in range(2,10+1,2):
    print(i)
</code></pre>

### **while문**
* 조건식이 참일 경우 반복
* do-while문이 존재하지 않음
<pre><code>while 조건식:
    실행문</code></pre>
<pre><code># 1~10 까지 출력
num = 1
while num < 10+1:
    print(num)
    num += 1</code></pre>

### **continue**
* 현재 실행 중인 루프를 종료하고 다음 루프를 실행 
<pre><code># 1~50까지 정수 중 3의 배수 더하기
sum = 0
for i in range(1,50+1):
    if i % 3 != 0: continue
    sum += i
print(sum)</code></pre>

### **break**
* 루프를 중단하고 반복문을 빠져나옴
<pre><code># 정수를 1부터 차례대로 더하는 과정에서
# 정수의 합이 500이 넘었을 때는 언제인지 구하시오.
sum = 0
for i in range(1,100+1):
    sum += i
    if sum >= 500:
        print(i)
        break
print(sum, i)
</code></pre>

### **for-else**
* for문이 끝난 후 실행
<pre><code># 1~10까지 정수의 총합을 구하고
# 반복이 끝나는 경우 완료 메세지 출력
sum = 0
for i in range(10):
    sum+=(i+1)
else:
    print(f'총합 계산 끝! : {sum}')</code></pre>

### **pass**
* 반복문의 실행문이 아직 정해지지 않았을 때 임시로 사용하는 값
<pre><code>for i in range(11):
    pass</code></pre>

---------------------------
Code
----
python : [04loop](https://github.com/hi-choi/python3/blob/master/04loop.py)<br>

Note
----

[Previous Document](https://github.com/hi-choi/python3/wiki)