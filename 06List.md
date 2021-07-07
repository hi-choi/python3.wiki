
리스트
=======================
Document
---
### **정의**
* 같은 유형의 데이터를 순차적으로 나열한 것
* 형태 : 대괄호([])안에 데이터를 나열, 데이터는 쉼표(,)로 구분
<pre><code># 파이썬 리스트
attendList = ['A','B','C','D','E']
print(attendList)

numbers = [1,2,3,4,5,6,7,8,9]
print(numbers)

complex = [1,2.0,3.14,40,'5',"6"]
print(complex)
</code></pre>
* 아이템(요소) : 리스트 안의 데이터
* 인덱스 : 아이템(요소)에 자동으로 부여되는 번호(0부터 시작)
<pre><code># 리스트의 모든 항목 조회
complex = [1,2.0,3.14,40,'5',"6"]
print(complex[0])
print(complex[1])
print(complex[2])
print(complex[3])
print(complex[4])
print(complex[5])</code></pre>
### **iterable**
<pre><code>for data in numbers: #iterable
    print(data)</code></pre>

### **리스트 적용 함수**
* len() : 리스트 길이 조회
<pre><code>complex = [1,2.0,3.14,40,'5',"6"]
len(complex)</code></pre>

* index : 아이템의 인덱스 값 조회
<pre><code>lang = ['c/c++','c#','python','java']
lang.index('python')</code></pre>

* append() : 리스트 끝에 새로운 아이템(요소) 추가
 <pre><code># append : 끝에 추가
hobby = ['독서','등산','요리']
hobby.append('배구')
print(hobby)</code></pre>

* insert() : 특정 위치에 새로운 아이템(요소)추가
<pre><code>number = [1,2,3,4,5,7,8,9]
number.insert(5,6)
print(number)</code></pre>

* extend() : 리스트 연결
<pre><code>listA = [1,2,3]
listB = [4,5,6]
listA.extend(listB)</code></pre>

* '+' : 리스트 연결
<pre><code>listA = [1,2,3]
listB = [4,5,6]
listA = listA + listB</code></pre>

* pop() : 리스트 맨 끝의 아이템 삭제
<pre><code>hobby = ['독서','등산','요리']
hobby.pop()
hobby</code></pre>

* del : 특정 인덱스의 아이템 삭제
<pre><code>hobby = ['독서','등산','요리']
del hobby[1]
hobby</code></pre>

* remove() : 특정 아이템 삭제
  * 삭제할 아이템이 여러 개 있는 경우 앞에 위치한 값이 우선적으로 삭제됨
<pre><code>fruits = ['사과', '망고', '당근', '수박', '포도', '참외', '토마토']
fruits.remove('당근')
fruits.remove('토마토')
</code></pre>

* sort() : 리스트 정렬
  * reverse가 False이면 오름차순, True면 내림차순으로 정렬
<pre><code>numbers = [5,1,3,4,2,6]
numbers.sort(reverse=True)
numbers
numbers.sort(reverse=False)
numbers</code></pre>

### **리스트 슬라이싱**
* 리스트명[n:m] : n ~ m-1 까지의 숫자 추출
<pre><code>alphabet = ['a','b','c','d','e','f','g','h','i','j']
alphabet[2:5] # 2~4 : c,d,e
alphabet[0:4] # 0~3 : a,b,c
alphabet[5:]  # 5~끝 : f,g,h,i,j

alphabet[-4:] # 끝에서 4번째 ~ 끝 : g,h,i,j
alphabet[:-6] # 처음 ~ 끝에서 5번째 : a,b,c,d
alphabet[-7:-11:-1] # 역순 출력 : d,c,b,a</code></pre>


---------------------------
Code
----
python : [05list](https://github.com/hi-choi/python3/blob/master/05list.py)<br>

Note
----

[Previous Document](https://github.com/hi-choi/python3/wiki)