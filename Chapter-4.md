# 영속성

* 처리하고 출력하기

Chapter 3 마지막 코드를 계속 이용하였다.

man, other이라는 빈 리스트를 만든 후, line_spoken 변수에서 불필요한 공백문자를 strip()매서드로 제거했다. 그런 다음 role 값에 따라 line_spoken을 각 리스트에 추가하고, 출력하는 코드로 수정하였다.

```python
man = []
other = []

try:
    data = open('sketch.txt')

    for each_line in data:
        try:
            (role, line_spoken) = each_line.split(':', 1)
            line_spoken = line_spoken.strip()
            if role == 'Man':
                man.append(line_spoken)
            elif role == 'Other Man':
                other.append(line_spoken)

        except ValueError:
            pass

    data.close()

except IOError:
    print('The data file is missing!')


print(man)
print(other)
```

쓰기 모드로 파일을 열어, man_data.txt와 other_data.txt 파일을 생성하게끔 했다. 위의 코드 뒤에 아래 코드를 추가했다.

(w 접근 모드를 사용하면 해당 파일을 열며, 기존에 파일이 있던 경우 이전 내용이 모두 지워진다. 기존에 없는 파일을 w 모드로 열면, 먼저 파일을 만든 후 쓰기 모드로 연다.

쓰기 모드를 위해 열때는 w, 파일의 끝에 추가하기 위해서는 a, 파일의 내용을 지우지 않고 읽고 쓰기 위해 열려면 w+모드를 사용한다.)

```python
try:
    man_file = open('man_data.txt', 'w')
    other_file = open('other_data.txt', 'w')

    print(man, file = man_file)
    print(other, file = other_file)

    man_file.close()
    other_file.close()

except IOError:
    print('File error')

#작업을 다 끝낸 후, 반드시 파일을 닫아야 한다.
#파일을 닫아야 캐시에 남아 있던 데이터도 실제 파일에 써지는데, 이를 flushing이라 한다.
```

만약, 위의 코드에서 두번째 print에서 문제가 발생할 경우, except로 넘어가 IOError를 처리한다. 그 과정에서 close()는 실행되지 않는다. 이를 해결하기 위해, finally을 이용한다.

어떤 에러가 생기더라도 반드시 실행해야 하는 코드가 있다면, try문의 finally 스위트에 추가한다.

```python
try:
    man_file = open('man_data.txt', 'w')
    other_file = open('other_data.txt', 'w')

    print(man, file = man_file)
    print(other, file = other_file)

except IOError:
    print('File error')

finally:
    man_file.close()
    other_file.close()
```



한편, 아래 코드는 어떤 에러가 출력되었는지를 확인시켜 준다.

```python
try:
    data = open('missing.txt')
    print(data.readline(), end='')

except IOError as err:
    print('File error: ' + str(err))

finally:
    if 'data' in locals():
        data.close()


#File error: [Errno 2] No such file or directory: 'missing.txt' 출력
```

또한, finally 대신, with을 사용하여 조금 간단하게 만드는 법을 살펴보았다.


```python
#finally 사용

try:
    data = open('its.txt', "w")
    print("It's ...", file=data)
except IOError as err:
    print('File error: ' + str(err))

finally:
    if 'data' in locals():
        data.close()
```

```python
#with 사용

try:
    with open('its.txt', "w") as data:
        print("It's ...", file=data)

except IOError as err:
    print('File error: ' + str(err))

```

위의 두 코드를 고려해, 작성한 코드를 수정했다.

```python
try:
    with open('man_data.txt', "w") as man_file:
        print(man, file = man_file)
    with open('other_data.txt', "w") as other_file:
        print(other, file = other_file)

except IOError as err:
    print('File error: ' + str(err))

```


최종적으로 완성된 코드는 아래와 같다. (*)
```python
import os

os.chdir('../chapter3')
a = os.getcwd()
print(a)

man = []
other = []

try:
    data = open('sketch.txt')

    for each_line in data:
        try:
            (role, line_spoken) = each_line.split(':', 1)
            line_spoken = line_spoken.strip()
            if role == 'Man':
                man.append(line_spoken)
            elif role == 'Other Man':
                other.append(line_spoken)

        except ValueError:
            pass

    data.close()

except IOError:
    print('The data file is missing!')

    
try:
    with open('man_data.txt', "w") as man_file:
        print(man, file = man_file)
    with open('other_data.txt', "w") as other_file:
        print(other, file = other_file)

except IOError as err:
    print('File error: ' + str(err))

```


* Chapter 2에서 다뤘던, print_lol 함수를 조금 수정했다.

4번째 인자를 추가해, 데이터를 쓸 곳을 지정했다.

(sys.stdout는 파이썬의 표준 출력 장치(화면)이며, 표준 라이브러리의 sys 모듈에 정의되어 있다.)

```python
def print_lol(the_list, indent = False, level = 0):
    for each_item in the_list:
        if isinstance(each_item, list):
            print_lol(each_item, indent, level+1)
        else:
            if indent:
                for tab_stop in range(level):
                    print("\t", end='')
            print(each_item)
```

```python
import sys

def print_lol(the_list, indent = False, level = 0, fh = sys.stdout):
    for each_item in the_list:
        if isinstance(each_item, list):
            print_lol(each_item, indent, level+1, fh)
        else:
            if indent:
                for tab_stop in range(level):
                    print("\t", end = '', file = fh)
            print(each_item, file = fh)
```

# pickling

파이썬은 pickle이라고 하는 표준 라이브러리를 제공한다. 리스트 뿐만 아니라 모든 파이썬 데이터 객체를 저장하고 읽을 수 있다.

데이터를 pickling하면 데이터는 영구적으로 존재하게 되며, 다른 프로그램이 읽을 수 있다.

(피클링 : 영구 저장소에 데이터 객체를 저장하는 처리

언피클링 : 영구 저장소에 저장된 데이터 객체를 읽어오는 처리)

```python
import pickle

with open('mydata.pickle', 'wb') as mysavedata:
    pickle.dump([1, 2, 'three'], mysavedata)

#pickle.dump() 함수는 데이터를 파일에 저장한다.

with open('mydata.pickle', 'rb') as myrestoredata:
    a_list = pickle.load(myrestoredata)

#pickle.load() 함수는 파일에서 데이터를 읽어온다.

print(a_list)
```

위에 표시해둔 (*) 코드에서, 마지막을 아래와 같이 수정해 pickling했다.

실행 결과, man_data.txt, other_data.txt 파일이 각각 피클링되어 생성되어 있는 것을 확인할 수 있다.

```python
try:
    with open('man_data.txt', "w") as man_file:
        print(man, file = man_file)
    with open('other_data.txt', "w") as other_file:
        print(other, file = other_file)

except IOError as err:
    print('File error: ' + str(err))
```