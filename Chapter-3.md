# 예외 처리하기

HeadFirstPython에서 sketch.txt파일을 다운받아 진행했다. (배우들 대사로 이루어진 파일)

os 모듈을 import하여 폴더를 이동했다. 제대로 이동했는지 확인하기 위해, 데이터 값을 출력시키는 것을 추가했다.

```python
import os

os.chdir('../chapter3')
a = os.getcwd()
print(a)

#결과값 : /Users/rimi/Documents/python_study/chapter3
```

open()함수를 이용해 sketch.txt파일을 열고, readline()으로 한 라인씩 읽은 후 print로 출력했다.

```python
data = open('sketch.txt')
print(data.readline(), end='')

#결과값 : Man : Is this the right room for an argument?
```

split() 메서드를 호출하여 콜론을 기준으로 문자열을 분할했다
```python
data = open('sketch.txt')
for each_line in data:
    (role, line_spoken) = each_line.split(':')
    print(role, end='')
    print(' said:', end='')
    print(line_spoken, end='')

#이렇게 했을 시, "ValueError: too many values to unpack (expected 2)" 발생
#콜론이 이중으로 나오는 경우를 처리하지 못함

```

split()은 선택적 인자를 이용해 데이터를 얼마까지 분할할 것인지 제어한다.

기본적으로 가능한 한 많이 분할하게 되어 있지만, 예제 데이터를 처리할 경우 두 부분만 필요하다.

split에 인자를 추가해 최대 두 부분으로 나누어지도록 설정했다.

```python
data = open('sketch.txt')
for each_line in data:
    (role, line_spoken) = each_line.split(':', 1)
    print(role, end='')
    print(' said:', end='')
    print(line_spoken, end='')

#"ValueError: not enough values to unpack (expected 2, got 1)" 오류 발생
#콜론이 없는 경우를 처리하지 못함

```

find() 메서드는 어떤 문자열 안에 다른 하위 문자열이 들어 있는지 확인할 수 있다. 이를 이용해 콜론의 위치를 찾아보았다.

```python
each_line = "I tell you, there's no such thing as a flying circus."
each_line.find(':')

#문자열이 콜론을 갖지 않으므로 find()가 -1를 반환. :찾지못했음

each_line = "I tell you: there's no such thing as a flying circus"
each_line.find(':')

#문자열이 콜론을 갖고 있어 find()가 10을 반환 :10번째에 콜론이 있음
```

위의 내용을 종합해 코드를 작성했다.

```python
import os

os.chdir('../chapter3')
a = os.getcwd()
print(a)

data = open('sketch.txt')
for each_line in data:
    if not each_line.find(':') == -1:
        (role, line_spoken) = each_line.split(':', 1)
        print(role, end='')
        print(' said:', end='')
        print(line_spoken, end='')

data.close()

```

예외를 처리하기 위해, try, except문을 사용했다.

```python
for each_line in data:
    try:
        (role, line_spoken) = each_line.split(':', 1)
        print(role, end='')
        print(' said:', end='')
        print(line_spoken, end='')
    except:
        pass


data.close()

```

한편, open할 데이터 파일이 삭제된 경우를 처리하기 위해, 두 가지 방법을 살펴보았다.

```python
try:
    
except:
    print('The data file is missing!')

#try문을 이용해 IOError를 처리한다.
```

```python
if os.path.exists('sketch.txt'):
    
else:
    print('The data file is missing!')

#if문을 사용해 IOError를 사전에 확인한다.
```

ValueError와 IOError만을 처리하도록 하여 예외 처리 코드를 범용에서 특정형으로 바꾸었다.

```python
try:
    data = open('sketch.txt')

    for each_line in data:
        try:
            (role, line_spoken) = each_line.split(':', 1)
            print(role, end='')
            print(' said:', end='')
            print(line_spoken, end='')
        except ValueError:
            pass

    data.close()

except IOError:
    print('The data file is missing!')

#ValueError : 데이터가 예상했던 형식에 맞지 않음
#IOError : 데이터에 제대로 접근할 수 없음
```

